# Data Connectors

Content Hub = packaged into `../Package/mainTemplate.json` via `../Data/Solution_RecordedFuture.json`.
Standalone = deployed directly with a "Deploy to Azure" button.

## `RecordedFuture_LogIngestion/` (tile "Recorded Future - Log Ingestion")

| File | Deploys | Used by |
|---|---|---|
| `RecordedFuture_ConnectorDefinition.json` | `dataConnectorDefinitions` `RecordedFuture` (kind `Customizable`) | Content Hub |
| `azuredeploy.json` | `Microsoft.Insights/dataCollectionEndpoints` `recorded-future-dce`; `Microsoft.OperationalInsights/workspaces/tables` `RecordedFuturePlaybookAlerts_V2_CL`, `RecordedFutureClassicAlerts_V2_CL`, `RecordedFutureThreatMap_V2_CL`, `RecordedFutureThreatMapMalware_V2_CL`, `RecordedFutureSandboxResults_V2_CL`; `Microsoft.Insights/dataCollectionRules` `recorded-future-dcr-playbook-alerts`, `-classic-alerts`, `-threatmap`, `-threatmap-malware`, `-sandbox-results` (stream `Custom-<table>` → table `<table>`); `dataConnectorDefinitions` `RecordedFuture` | Standalone (Playbooks readme, tile step 1 via `aka.ms/sentinel-RecordedFutureDataConnector-azuredeploy`, `prerequisitesDeployTemplateFile` of the Log Ingestion playbooks) |

## `RecordedFuture_ccf/` (tile "Recorded Future (via Codeless Connector Framework)")

| File | Deploys | Used by |
|---|---|---|
| `RecordedFuture_ConnectorDefinition.json` | `dataConnectorDefinitions` `RecordedFutureCCF` (kind `Customizable`) | Content Hub |
| `RecordedFuture_PollerConfig.json` | `dataConnectors` `RecordedFuturePBA<uniqueString(friendlyName)>` (kind `RestApiPoller`), created per connection | Content Hub |
| `RecordedFuture_DCR.json` | `dataCollectionRules` `RecordedFutureCCFDCR`, stream `Custom-RecordedFuturePlaybookAlerts_V2_CL` → table `RecordedFuturePlaybookAlerts_V2_CL` | Content Hub |
| `table_RecordedFuturePlaybookAlerts_V2_CL.json` | `workspaces/tables` `RecordedFuturePlaybookAlerts_V2_CL` | Content Hub |
| `azuredeploy_RecordedFuture_ccf.json` | table, DCR (on an existing DCE), connector definition and an active poller, as above | Standalone |

The packaging tool picks up the CCF poller, DCR and table files from the folder of the
CCF connector definition listed in `Solution_RecordedFuture.json`.

## Duplication

Each file has a `_comment` naming its counterparts: top-level, in the first object for arrays,
and under `metadata` in the two `azuredeploy*.json` templates (ARM rejects unknown root keys).

| What | Copy 1 | Copy 2 | Keep in sync |
|---|---|---|---|
| Log Ingestion tile | `RecordedFuture_LogIngestion/RecordedFuture_ConnectorDefinition.json` | `dataConnectorDefinitions` resource in `RecordedFuture_LogIngestion/azuredeploy.json` | `connectorUiConfig` (queries, text, instruction steps, criteria) |
| CCF tile | `RecordedFuture_ccf/RecordedFuture_ConnectorDefinition.json` | `dataConnectorDefinitions` in `azuredeploy_RecordedFuture_ccf.json` | whole definition |
| CCF poller | `RecordedFuture_ccf/RecordedFuture_PollerConfig.json` | `dataConnectors` in `azuredeploy_RecordedFuture_ccf.json` | request, paging, auth, `addOnAttributes` |
| CCF DCR | `RecordedFuture_ccf/RecordedFuture_DCR.json` | `dataCollectionRules` in `azuredeploy_RecordedFuture_ccf.json` | streams, `transformKql`, outputs |
| CCF table | `RecordedFuture_ccf/table_RecordedFuturePlaybookAlerts_V2_CL.json` | `tables` in `azuredeploy_RecordedFuture_ccf.json` | schema |
| `RecordedFuturePlaybookAlerts_V2_CL` stream, `transformKql`, table schema | `RecordedFuture_LogIngestion/azuredeploy.json` (`recorded-future-dcr-playbook-alerts` + table) | `RecordedFuture_ccf/RecordedFuture_DCR.json`, `table_RecordedFuturePlaybookAlerts_V2_CL.json`, `azuredeploy_RecordedFuture_ccf.json` | columns and types; both write to the same table and each install re-PUTs it |
