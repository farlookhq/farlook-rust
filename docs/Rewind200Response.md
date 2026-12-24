# Rewind200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. |
**title** | Option<**String**> |  | [optional]
**author** | Option<**String**> |  | [optional]
**published_date** | Option<**String**> |  | [optional]
**summary** | Option<[**serde_json::Value**](.md)> | Plain text, a validated structured object or null when structured output is unavailable. | [optional]
**summary_source** | Option<**String**> |  | [optional]
**highlights** | Option<**Vec<String>**> |  | [optional]
**highlights_source** | Option<**String**> |  | [optional]
**sample** | Option<**bool**> |  | [optional]
**request_id** | **String** |  |
**usage** | [**models::Search200ResponseUsage**](search_200_response_usage.md) |  |
**markdown** | Option<**String**> |  | [optional]
**html** | Option<**String**> |  | [optional]
**captured_at** | Option<**String**> |  | [optional]
**diff** | Option<**String**> |  | [optional]
**from** | Option<**String**> |  | [optional]
**to** | Option<**String**> |  | [optional]
**timeline** | Option<**Vec<String>**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
