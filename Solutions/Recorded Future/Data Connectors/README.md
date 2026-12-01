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
Codeless Connector Framework (CCF) connector: the **Recorded Future (via Codeless Connector Framework)** tile.
Each connection imports one data type; today only **Playbook Alerts** (replaces the `RecordedFuture-Playbook-Alert-Importer` Logic App).

**Setup**
1. Install the solution (Contributor on the workspace resource group).
2. Disable the Playbook Alert Importer Logic App, otherwise alerts are imported twice.
3. Data connectors > the tile > **Add connection** > **Connect** (needs **Microsoft Sentinel Contributor** on the workspace).

**Settings:** connection name, API token, API base URL (default `https://api.recordedfuture.com/gw/azure`),
data type, optional category/priority/status filters (empty = all). Connections can be deleted, not edited.

**Troubleshooting:** Connect or polling fails? The token is usually wrong or expired: delete the connection and add it again.

**How it works**
- `RecordedFuture_PollerConfig.json`: `RestApiPoller`, `GET /playbook-alert/export` with `X-RFToken`, every 5 minutes over an
  `updated_from`/`updated_until` window, `limit=25`, `NextPageToken` paging on `next`. One poller per data type, gated by `condition`.
  Every poller must set `addOnAttributes.dataType` and `addOnAttributes.filters` (the grid columns).
- `RecordedFuture_DCR.json` + `table_RecordedFuturePlaybookAlerts_V2_CL.json`: own DCR (`RecordedFutureCCFDCR`) writing into the
  existing `RecordedFuturePlaybookAlerts_V2_CL` table. Keep stream, `transformKql` and table schema in sync with `azuredeploy.json`
  (an install re-PUTs the table).
- Name limits: the portal names the DCR `Microsoft-Sentinel-<name>-<12 chars>` (max 64), so keep the DCR name ≤ ~25 chars.
  Poller names are `RecordedFuturePBA` + `uniqueString(friendlyName)` (30 chars, limit 64).
- `azuredeploy_RecordedFuture_ccf.json`: manual-test template (tile, table, DCR on an existing DCE, active poller) without Content Hub.
- To add a data type: a `dataTypes` option, a gated poller, and its stream/table in the DCR and table files.

**Packaging:** run `Tools/Create-Azure-Sentinel-Solution/V3/createSolutionV3.ps1` on `Data/Solution_RecordedFuture.json`;
it updates `Package/mainTemplate.json`, `createUiDefinition.json` and the version zip.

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

