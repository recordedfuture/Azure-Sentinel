# Data Connectors

Two data connector tiles. Each can be installed from Content Hub (packaged into
`../Package/mainTemplate.json` via `../Data/Solution_RecordedFuture.json`) or deployed
standalone with a "Deploy to Azure" button.

## `RecordedFuture_LogIngestion/`

Tile: **Recorded Future - Log Ingestion**. Infrastructure for the Logic App importers.

- `RecordedFuture_ConnectorDefinition.json`: the tile. Content Hub.
- `azuredeploy.json`: standalone template. Deploys:
  - the tile
  - data collection endpoint `recorded-future-dce`
  - 5 tables: `RecordedFuturePlaybookAlerts_V2_CL`, `RecordedFutureClassicAlerts_V2_CL`,
    `RecordedFutureThreatMap_V2_CL`, `RecordedFutureThreatMapMalware_V2_CL`, `RecordedFutureSandboxResults_V2_CL`
  - 5 data collection rules `recorded-future-dcr-*`, one per table

## `RecordedFuture_ccf/`

Tile: **Recorded Future (via Codeless Connector Framework)**. Polls the BFI
(`/playbook-alert/export`) every 5 minutes. Content Hub files:

- `RecordedFuture_ConnectorDefinition.json`: the tile.
- `RecordedFuture_PollerConfig.json`: the poller, created once per connection ("Add connection").
- `RecordedFuture_DCR.json`: data collection rule `RecordedFutureCCFDCR`, writing to `RecordedFuturePlaybookAlerts_V2_CL`.
- `table_RecordedFuturePlaybookAlerts_V2_CL.json`: the table.

Standalone:

- `azuredeploy_RecordedFuture_ccf.json`: deploys all of the above in one go, with an active poller.

## Duplication

Each file has a `_comment` naming its copies (under `metadata` in the `azuredeploy*.json` templates).

- The Log Ingestion tile is in both its definition file and `azuredeploy.json`.
- The CCF tile, poller, DCR and table are in their own files and in `azuredeploy_RecordedFuture_ccf.json`.
- The `RecordedFuturePlaybookAlerts_V2_CL` table schema and DCR transform are in both folders:
  both tiles write to the same table, so keep the columns identical.
