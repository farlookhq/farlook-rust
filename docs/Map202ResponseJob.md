# Map202ResponseJob

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**r#type** | **String** |  | 
**status** | **String** |  | 
**credits_reserved** | **i32** |  | 
**credits_charged** | **i32** |  | 
**created_at** | **String** |  | 
**updated_at** | **String** |  | 
**result** | Option<[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)> | Present after success. The result shape depends on job type. | [optional]
**error** | Option<**String**> | Present when the job has an error. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


