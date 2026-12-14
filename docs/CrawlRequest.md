# CrawlRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **String** | Public HTTP(S) page URL. Private/reserved addresses and embedded credentials are rejected. | 
**max_pages** | Option<**i32**> |  | [optional][default to 10]
**formats** | Option<**Vec<String>**> | Representations returned under content. HTML is sanitized main-content HTML, not the original page. | [optional][default to ["markdown"]]
**include_raw_html** | Option<**bool**> | Also return the fetched, untrusted original HTML under raw_html. Never render it directly. | [optional][default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


