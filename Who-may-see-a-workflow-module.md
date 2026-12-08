The Business Cockpit keeps a list of the workflow modules which registered with it, and a user
sees only some of them. This page is about the two beans of `io.vanillabp.spi.cockpit.workflowmodules`
your workflow module brings for that: one says which groups may see the module, the other gives the
module's group hierarchy where it has to change while the application runs.

What the cockpit does with the answers, the list of modules in the GUI API, the group hierarchy in
the configuration and how a cockpit of your own shows hidden modules, is in
[Security](https://github.com/vanillabp/business-cockpit/wiki/Security) of the cockpit's wiki.

1. [The groups which may see a module](#the-groups-which-may-see-a-module)<br>
   `WorkflowModuleDetailsProvider`, and the module nobody sees.
1. [What the bean does not decide](#what-the-bean-does-not-decide)<br>
   Tasks, cases and the proxy path.
1. [A hierarchy which changes while the application runs](#a-hierarchy-which-changes-while-the-application-runs)<br>
   `WorkflowModuleGroupHierarchy` and its event.

## The groups which may see a module

The module decides who may see it, with one bean:

```java
public interface WorkflowModuleDetailsProvider {
    String getWorkflowModuleId();
    List<String> getAccessibleToGroups();
}
```

```java
@Component
public class TaxiRideModule implements WorkflowModuleDetailsProvider {

    @Override
    public String getWorkflowModuleId() {
        return "taxi-ride";
    }

    @Override
    public List<String> getAccessibleToGroups() {
        return List.of("DISPATCH", "DRIVERS");
    }

}
```

`getWorkflowModuleId()` is the id the module is configured with. The cockpit adapter asks the bean
when it registers the module at the cockpit, and the registration carries the groups. A member of
one of these groups sees the module.

A module without such a bean, or with an empty list, is seen by nobody. So every workflow module
brings this bean. There is one bean per module, and two beans for the same module stop the
application from starting. The workflow module may bring the bean itself, so the application does
not have to know about it.

A module which names no group is called dangling. It is in nobody's list, and asking for it by its
id answers 404 to everybody. So a user interface loads none of its forms and pages. When the cockpit
stores such a registration, it logs a warning which names the module and the bean:

```
The workflow module 'loan-approval' registered without any group it is accessible to, so it is
hidden from every user and no user can load its forms. Add a bean which implements
WorkflowModuleDetailsProvider to the workflow module and name the groups in getAccessibleToGroups():
every candidate group of its user tasks and every group which may see its cases.
```

The warning shows once for each change of the registration. A module which registers again with
the same values at its next start does not log it again.

## What the bean does not decide

The bean decides which modules the list shows and which module can be opened, and nothing else.

It does not decide about the task list and the case list. Whether a user sees a task or a case is
decided for each of them, from what was reported about it: the candidates of a task, the admitted
users, and the groups and users a case is accessible to, see
[Reporting workflows and user tasks](Reporting-workflows-and-user-tasks). So a user who may not see
a module may still see its tasks and cases. But a user interface loads the forms and pages of a
module only from the modules in the list. Such a user finds the task and gets no form.

So name every group which is a candidate of one of the module's user tasks, and every group which
sees one of its cases, in `getAccessibleToGroups`. Or let it stand for one of these groups in the
group hierarchy of the module. A group for one feature, like the members who may start a process
from the header, is a role the module checks itself. The blueprint
[`cockpit-header-extension`](https://github.com/vanillabp-blueprints/cockpit-header-extension-backend-springboot)
keeps that role apart from the access group.

The bean does not protect the module either. The proxy path `/wm/<workflow-module-id>/` of the
cockpit needs the login of the cockpit, but it does not ask for the groups. So a user who is logged
in and knows an address of the module reaches it, and the module checks the request itself, see
[Reaching a workflow module](https://github.com/vanillabp/business-cockpit/wiki/Security#reaching-a-workflow-module).

## A hierarchy which changes while the application runs

A group hierarchy says which other groups a group stands for: a member of `TEAM_LEAD` counts as a
member of `TEAM_MEMBER` as well. Usually it is configuration, written below
`vanillabp.workflow-modules.<workflow-module-id>.cockpit.group-hierarchy`, and
[Groups and how they grow](https://github.com/vanillabp/business-cockpit/wiki/Security#groups-and-how-they-grow)
says what the cockpit does with it.

Sometimes the hierarchy has to change while the application runs. One example is a test environment
in which a team works out its roles and their rights, and copies the result into the configuration
once it is done. Then the hierarchy comes from a bean which implements `WorkflowModuleGroupHierarchy`:

```java
@Component
public class TaxiRideGroupHierarchy implements WorkflowModuleGroupHierarchy {

  private volatile Map<String, Collection<String>> hierarchy = Map.of(
      "TEAM_LEAD", List.of("TEAM_MEMBER"));

  @Autowired
  private ApplicationEventPublisher events;

  @Override
  public String getWorkflowModuleId() {
    return "taxi-ride";
  }

  @Override
  public Map<String, Collection<String>> getGroupHierarchy() {
    return hierarchy;
  }

  public void change(Map<String, Collection<String>> newHierarchy) {
    hierarchy = Map.copyOf(newHierarchy);
    events.publishEvent(new WorkflowModuleGroupHierarchyChangedEvent("taxi-ride"));
  }

}
```

`getGroupHierarchy()` maps each group to the groups it stands for, and an empty map means that no
group stands for another. The cockpit adapter asks the bean when it registers the module at the
cockpit. That happens once when the application starts, and again for every
`WorkflowModuleGroupHierarchyChangedEvent`. On Spring Boot publish the event through the
`ApplicationEventPublisher`, on Quarkus fire it through `jakarta.enterprise.event.Event`. The cockpit
uses the new hierarchy from the next request on.

The module leaves out `group-hierarchy` then. The application does not start if a module has the
bean and the key, if two beans answer for one module, or if a bean answers for a module which
reports nothing to the cockpit. The message says which bean and which key it found. Publishing the
event for a module which does not report to the cockpit makes the publisher fail.

If your module resolves the groups of its own requests with this hierarchy, ask the bean on every
request, for example in the group resolver you pass to `JwtAuthenticationTokenMapper` of the module
`support`:

```java
new JwtAuthenticationTokenMapper(properties, userDirectoryService,
    groups -> GroupHierarchyResolver.resolveGroups(
        List.of(taxiRideGroupHierarchy.getGroupHierarchy()), groups));
```

On Quarkus the same goes into a bean of type `GroupResolver`:

```java
@ApplicationScoped
public class TaxiRideGroups implements GroupResolver {

  @Inject
  TaxiRideGroupHierarchy taxiRideGroupHierarchy;

  @Override
  public Collection<String> resolve(Collection<String> groups) {
    return GroupHierarchyResolver.resolveGroups(
        List.of(taxiRideGroupHierarchy.getGroupHierarchy()), groups);
  }

}
```

Neither the adapter nor the resolver keeps a copy, so there is no cache to clear after a change.
