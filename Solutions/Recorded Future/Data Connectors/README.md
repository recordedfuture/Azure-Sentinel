# Data Connectors

## Files

### `RecordedFuture_ConnectorDefinition.json`
`Customizable` connector definition for the **Recorded Future - Log Ingestion** tile.
Listed in `../Data/Solution_RecordedFuture.json` and baked into `../Package/mainTemplate.json`
by the packaging tool. This is what makes the connector appear in the Sentinel Data Connectors
gallery after a Content Hub / solution install.

### `azuredeploy.json`
Standalone ARM template that deploys the full infrastructure stack shared by the Log Ingestion
API playbooks:
- Data Collection Endpoint (DCE)
- 5 Data Collection Rules (DCRs)
- 5 Log Analytics custom tables (`RecordedFuturePlaybookAlerts_V2_CL`, `RecordedFutureClassicAlerts_V2_CL`,
  `RecordedFutureThreatMap_V2_CL`, `RecordedFutureThreatMapMalware_V2_CL`, `RecordedFutureSandboxResults_V2_CL`)
- Connector definition tile (see duplication note below)

Used by the "Deploy to Azure" button in the [Playbooks README](../Playbooks/readme.md) and in the
connector's own instruction steps. Deploy this before deploying any of the 6 playbooks that use
the Log Ingestion API (`RecordedFuture-Alert-Importer`, `RecordedFuture-Playbook-Alert-Importer`,
`RecordedFuture-ThreatMap-Importer`, `RecordedFuture-ThreatMapMalware-Importer`,
`RecordedFuture-Sandbox_StorageAccount`, `RecordedFuture-Sandbox_Outlook_Attachment`).

### `RecordedFuture_ccf/` (preview)
Codeless Connector Framework (CCF) connector, packaged by `Tools/Create-Azure-Sentinel-Solution/V3/createSolutionV3.ps1`.
One **Recorded Future (via Codeless Connector Framework)** tile (`RecordedFutureCCF`) with an **Add connection**
dialog (`DataConnectorsGrid`/`ContextPane`). Each connection imports exactly one data type (single-select); today the only one is
**Playbook Alerts**, which replaces the `RecordedFuture-Playbook-Alert-Importer` Logic App.
- `RecordedFuture_ConnectorDefinition.json`: the tile. The dialog has a required connection name (`friendlyName`), the
  API token, the API base URL (`apiBaseUrl`, configurable, defaults to prod `https://api.recordedfuture.com/gw/azure`), a required single-select `dataTypes` dropdown (one data type per connection, preselected to `PlaybookAlerts`),
  and optional multi-select filters for playbook alert categories, priorities and statuses (empty means all).
  The grid has three generic columns, the same for every data type: **Name** (`addOnAttributes.friendlyName`),
  **Data type** (`addOnAttributes.dataType`) and **Filters** (`addOnAttributes.filters`). Connections can only be
  deleted, not edited.
- `RecordedFuture_PollerConfig.json`: one `RestApiPoller` per data type, gated by `condition`
  (`contains(parameters('dataTypes'), 'PlaybookAlerts')`). Playbook Alerts: `GET /gw/azure/playbook-alert/export`
  (BFI contract `GET /playbook-alert/export`), `X-RFToken`, polled every 5 minutes. Query parameters:
  `updated_from`/`updated_until` (the 5-minute window), `limit` (1..100, we send 25), optional comma-separated
  `categories`/`priorities`/`statuses` (empty = all) and `next`. The response is `{data, next}`; `next` is an opaque
  token, present only when the page is full, and is sent back as the `next` query parameter (`NextPageToken` paging).
  Bad parameters return 400. The tile's "Playbook alerts without duplicates" sample query
  (`arg_max(TimeGenerated, *) by id, updated_date`) covers rare duplicates (e.g. retried polls).
  The packaging tool emits every Dropdown parameter as `type: array`, single-select included (the portal passes a
  one-element array, cf. QualysVM's `parameters('x')[0]`), so `contains()` and `join()` work on all of them.
  Multi-select values are sent as comma-separated strings (`join(parameters('x'), ',')`).
  To add a data type: add an option to `dataTypes`, a gated poller, and its stream/table to the DCR and table files.
  **Convention: every poller must set `addOnAttributes.dataType`** (a readable label, e.g. `Playbook Alerts`) **and
  `addOnAttributes.filters`** (a readable summary of its filters built with ARM expressions, e.g.
  `Categories: All; Priorities: High,Moderate; Statuses: All`, where an empty selection becomes `All` via
  `if(empty(parameters('x')), 'All', join(parameters('x'), ','))`; use `[[` so it is evaluated at Connect time).
  The grid only reads these two attributes, so a poller that omits them shows blank cells.
- Poller names: `RecordedFuturePBA` + `uniqueString(parameters('friendlyName'))` (17 + 13 = 30 chars; the
  `Microsoft.SecurityInsights/dataConnectors` limit is 64), as Trend Micro CAS does. The packaging tool passes a name
  that starts with `[[concat` through unchanged, so no `newGuid()` is appended. Re-adding a connection with the same
  name therefore replaces it instead of creating a duplicate.
- Permissions (shown on the tile as prerequisites):
  - Install the solution (deploys the DCR and the table): **Contributor**, or **Monitoring Contributor** +
    **Log Analytics Contributor**, on the workspace's resource group.
  - **Add connection** → Connect (deploys only a `Microsoft.SecurityInsights/dataConnectors` `RestApiPoller`; no DCR,
    table or role assignment): **Microsoft Sentinel Contributor** on the workspace
    (workspace read/write/delete), or **Contributor** on its resource group. Without it, Connect fails at runtime
    with a permissions error.
  - The workspace permission check at the top of the tile doesn't flag missing roles: a non-admin user sees no
    cross there (verified in the portal). So the **Add connection** pane shows the required role in an
    `InfoMessage` at the top.
  - The tile's `permissions.resourceProvider` list only lists `Microsoft.OperationalInsights/workspaces`. Deploying
    the connector definition rejects any other provider; the API error lists the only accepted values:
    `Microsoft.OperationalInsights/solutions`, `Microsoft.OperationalInsights/workspaces`,
    `Microsoft.OperationalInsights/workspaces/datasources`, `microsoft.aadiam/diagnosticSettings`,
    `Microsoft.OperationalInsights/workspaces/sharedKeys` and `Microsoft.Authorization/policyAssignments`. The DCR
    (`Microsoft.Insights/dataCollectionRules`) and data connector (`Microsoft.SecurityInsights/dataConnectors`)
    permissions can therefore only be shown as text, in the "Azure roles" custom prerequisite.
- `RecordedFuture_DCR.json`, `table_RecordedFuturePlaybookAlerts_V2_CL.json`: DCR and table installed with the
  connector. The stream declaration, `transformKql` and table schema are copied from `azuredeploy.json`; keep them
  in sync (a Content Hub install re-PUTs the table, so a column missing here would be removed).
- `azuredeploy_RecordedFuture_ccf.json`: manual-test template. Deploys the tile, table, DCR (on an existing DCE,
  default `recorded-future-dce`) and an active Playbook Alerts poller directly, without Content Hub.
  `apiEndpoint` can point at a non-production BFI.

The CCF DCR is named `RecordedFutureCCFDCR`, not `recorded-future-dcr-playbook-alerts`.
The packaging tool points a CCF DCR at a DCE named after the workspace, so reusing the Logic App's DCR name
would re-point that DCR away from `recorded-future-dce` on install (and back on a redeploy of `azuredeploy.json`),
which could break whichever path wrote last.

Keep the CCF DCR name short (at most ~25 characters). On Connect, the portal creates the DCR as
`Microsoft-Sentinel-<DCR name>-<first 12 characters of the workspace customerId>`, and DCR names are limited to
64 characters. The old name `recorded-future-dcr-playbook-alerts-ccf` made that 71 characters and Connect failed
with `InvalidPayload`. `RecordedFutureCCFDCR` gives 52. Both DCRs write the same stream into the same table, so the
data is identical whichever path ingests it.

## Known duplication

### Connector tile

The connector UI tile content exists in two forms due to limitations of the packaging/deployment model:

| Content | Packager source | Standalone ARM |
|---|---|---|
| Connector UI tile | `RecordedFuture_ConnectorDefinition.json` | `azuredeploy.json` (`Microsoft.OperationalInsights/workspaces/providers/dataConnectorDefinitions` resource, `kind: Customizable`) |

If you update one (queries, description, instruction steps, connectivity criteria, etc.), update
its counterpart.

## Upgrading

`azuredeploy.json` has **no automatic Content Hub "update available" notification** — it's a
standalone template, not a tracked content item. When it changes (e.g. new DCR/table columns),
**existing customers must manually redeploy it** (same resource group) to pick up the change.
Check `metadata.releaseNotes` here and the top-level `ReleaseNotes.md` for what changed.

