# ContentsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ids** | **Vec<String>** |  |
**text** | Option<**bool**> |  | [optional][default to true]
**snapshot_as_of** | **String** | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. |
**summary** | Option<[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)> | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional]
**highlights** | Option<[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)> | Request excerpts with true or an object. Set semantic to use AI. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
