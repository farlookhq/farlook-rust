# SearchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **String** | Nonempty search query. | 
**search_depth** | Option<**String**> |  | [optional][default to Basic]
**max_results** | Option<**i32**> | Maximum number of results. | [optional][default to 10]
**formats** | Option<**Vec<String>**> | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional][default to ["markdown"]]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


