# CreateMonitorRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**interval_seconds** | Option<**i32**> |  | [optional][default to 3600]
**max_pages** | Option<**i32**> | Include the starting URL. Set above 1 to discover same-origin links. | [optional][default to 1]
**alerts** | Option<[**models::CreateMonitorRequestAlerts**](create_monitor_request_alerts.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
