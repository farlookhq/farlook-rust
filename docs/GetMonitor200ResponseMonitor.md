# GetMonitor200ResponseMonitor

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  |
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**interval_seconds** | **i32** |  | [default to 3600]
**max_pages** | **i32** | Include the starting URL. Set above 1 to discover same-origin links. | [default to 1]
**channels** | **Vec<String>** |  |
**status** | **String** |  |
**checked_at** | Option<**String**> |  |
**next_check_at** | **String** |  |
**failures** | **i32** |  |
**last_change** | Option<[**serde_json::Value**](.md)> |  |
**pages** | Option<[**Vec<models::GetMonitor200ResponseMonitorPagesInner>**](get_monitor_200_response_monitor_pages_inner.md)> | Included for site monitors. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
