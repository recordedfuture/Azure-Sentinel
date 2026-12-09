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

  Deploy it before the Log Ingestion playbooks (Alert, Playbook Alert, ThreatMap and
  ThreatMapMalware importers, and the two Sandbox playbooks). It's linked from the
  [Playbooks README](../Playbooks/readme.md), the tile's step 1 and the playbooks'
  `prerequisitesDeployTemplateFile`.

## `RecordedFuture_ccf/`

Tile: **Recorded Future (via Codeless Connector Framework)**. Polls the BFI
(`/playbook-alert/export`) every 5 minutes. Content Hub files:

- `RecordedFuture_ConnectorDefinition.json`: the tile.
- `RecordedFuture_PollerConfig.json`: the poller, created once per connection ("Add connection")
  and named `RecordedFuturePBA<hash of the connection name>`.
- `RecordedFuture_DCR.json`: data collection rule `RecordedFutureCCFDCR`, writing to `RecordedFuturePlaybookAlerts_V2_CL`.
- `table_RecordedFuturePlaybookAlerts_V2_CL.json`: the table.

Standalone:

- `azuredeploy_RecordedFuture_ccf.json`: deploys all of the above in one go, with an active poller.

The packaging tool finds the poller, DCR and table files through the folder of the CCF
connector definition listed in `../Data/Solution_RecordedFuture.json`.

## Duplication

The tiles exist both as Content Hub sources and inside the standalone templates. If you
change one copy, update the other. Each file has a `_comment` naming its copies (under
`metadata` in the `azuredeploy*.json` templates, since ARM rejects unknown root keys).

| Content | Content Hub source | Standalone ARM |
|---|---|---|
| Log Ingestion tile | `RecordedFuture_LogIngestion/RecordedFuture_ConnectorDefinition.json` | `RecordedFuture_LogIngestion/azuredeploy.json` |
| CCF tile | `RecordedFuture_ccf/RecordedFuture_ConnectorDefinition.json` | `RecordedFuture_ccf/azuredeploy_RecordedFuture_ccf.json` |
| CCF poller | `RecordedFuture_ccf/RecordedFuture_PollerConfig.json` | `RecordedFuture_ccf/azuredeploy_RecordedFuture_ccf.json` |
| CCF data collection rule | `RecordedFuture_ccf/RecordedFuture_DCR.json` | `RecordedFuture_ccf/azuredeploy_RecordedFuture_ccf.json` |
| `RecordedFuturePlaybookAlerts_V2_CL` table | `RecordedFuture_ccf/table_RecordedFuturePlaybookAlerts_V2_CL.json` | `RecordedFuture_ccf/azuredeploy_RecordedFuture_ccf.json` and `RecordedFuture_LogIngestion/azuredeploy.json` |

Both tiles write to `RecordedFuturePlaybookAlerts_V2_CL`, so its columns and the DCR
transform must stay identical in all three places.

## Upgrading

`azuredeploy.json` and `azuredeploy_RecordedFuture_ccf.json` are standalone templates, so
Content Hub doesn't notify about updates to them. When they change (e.g. new columns),
existing customers must redeploy them into the same resource group. See `metadata.releaseNotes`
in the template and `../ReleaseNotes.md`.
