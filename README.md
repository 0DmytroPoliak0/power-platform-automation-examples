# Power Apps and Power Automate Workflow Examples

Explore three patterns from Microsoft 365 operations workflows. The examples show how a request starts in Microsoft Forms or Power Apps, how an approval can update a SharePoint list, and how a scheduled flow can inventory contact lists.

| Example | Source | Reuse |
| --- | --- | --- |
| Forms approval | [Action graph](workflows/forms-approval.json) | Receive a form response, retrieve the response, request approval, record the result, and send notifications. |
| Contact list inventory | [Action graph](workflows/contact-list-inventory.json) | Run on a schedule, enumerate configured lists, read contact items, and look up user profiles for a destination inventory. |
| Request registry | [Power Fx formulas](power-apps/request-registry.powerfx) | Populate a canvas app form with project and site lookups, validate the request, and submit it to a development list. |

## Rebuild in a development environment

- For the approval flow, create a test Microsoft Form and a SharePoint requests list. Add the actions and their dependencies from the graph. Map form responses to the list and bind your own Forms, SharePoint, approvals, and email connections.
- For the inventory flow, start with one demo list. Review the destination fields and the update action before turning on its recurrence trigger.
- For the canvas app, create demo lists named Demo Requests, Demo Projects, and Demo Sites. Add a form and lookup controls, then paste each formula into the property named in its comment. Use the [example request rows](examples/requests.csv) to seed a demo.

The workflow JSON records action types, connector operations, branches, expressions, and dependencies from reviewed exports. Placeholder values identify inputs to configure. These files are source references for rebuilding a solution. Importable Power Platform solutions also require the solution package, environment variables, and resolved connection references.

[Export a solution cloud flow](https://learn.microsoft.com/en-us/power-automate/export-flow-solution) · [Power Apps canvas source format](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/power-apps-yaml)

