# ExtractRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. | 
**formats** | Option<**Vec<String>**> | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional][default to ["markdown"]]
**include_raw_html** | Option<**bool**> | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional][default to false]
**schema** | Option<[**serde_json::Value**](.md)> | Optional bounded JSON Schema (object, arrays and primitive types; no external references). | [optional]
**snapshot_as_of** | Option<**String**> | Latest archived version by YYYY-MM-DD at 00:00 UTC, or an exact UTC cutoff like 2025-01-01T12:00:00.000Z. No live fetch. | [optional]
**summary** | Option<[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)> | Request a summary with true or an object. Optional bounded JSON Schema for structured results. | [optional]
**highlights** | Option<[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)> | Request excerpts with true or an object. Set semantic to use AI. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


