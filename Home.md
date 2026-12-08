This is the wiki of the SPI for Java of the VanillaBP Business Cockpit,
`io.vanillabp.businesscockpit:spi-for-java`. The SPI holds the annotations and interfaces your
workflow module's business code is written with to tell the Business Cockpit about its user tasks
and its business cases. It extends [VanillaBP's own SPI](https://github.com/vanillabp/spi-for-java/wiki).

The wiki describes Business Cockpit 1.0, which runs on VanillaBP 2.0. How the cockpit is run, how a
workflow module is connected to it and how a cockpit of your own is built is in the
[wiki of the Business Cockpit](https://github.com/vanillabp/business-cockpit/wiki).

1. [Reporting workflows and user tasks](Reporting-workflows-and-user-tasks)<br>
   `@UserTaskDetailsProvider`, `@WorkflowDetailsProvider`, the details they return, the initiator,
   and `BusinessCockpitService`.
1. [Who may see a workflow module](Who-may-see-a-workflow-module)<br>
   `WorkflowModuleDetailsProvider`, and `WorkflowModuleGroupHierarchy` for a group hierarchy which
   changes while the application runs.

A workflow module usually gets the SPI through the module `support` of the Business Cockpit, which
depends on it, see
[What a module takes from `support`](https://github.com/vanillabp/business-cockpit/wiki/Connecting-a-workflow-module#what-a-module-takes-from-support).
