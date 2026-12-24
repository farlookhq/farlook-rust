# Extract200ResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. | 
**title** | Option<**String**> |  | 
**description** | Option<**String**> |  | 
**links** | [**models::Extract200ResponseDataInnerLinks**](extract_200_response_data_inner_links.md) |  | 
**content** | [**models::Search200ResponseContent**](search_200_response_content.md) |  | 
**raw_html** | Option<**String**> |  | [optional]
**json** | Option<[**serde_json::Value**](.md)> |  | [optional]
**captured_at** | Option<**String**> |  | [optional]
**author** | Option<**String**> |  | [optional]
**published_date** | Option<**String**> |  | [optional]
**summary** | Option<[**serde_json::Value**](.md)> | Plain text, a validated structured object or null when structured output is unavailable. | [optional]
**summary_source** | Option<**String**> |  | [optional]
**highlights** | Option<**Vec<String>**> |  | [optional]
**highlights_source** | Option<**String**> |  | [optional]
**sample** | Option<**bool**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


