# \FarlookApi

All URIs are relative to *https://farlook.invalid*

Method | HTTP request | Description
------------- | ------------- | -------------
[**auth_status**](FarlookApi.md#auth_status) | **GET** /v1/auth/status | Check your API key
[**batch_extract**](FarlookApi.md#batch_extract) | **POST** /v1/batch-extract | Extract a list of public pages
[**cancel_job**](FarlookApi.md#cancel_job) | **POST** /v1/jobs/{id}/cancel | Cancel a job
[**contents**](FarlookApi.md#contents) | **POST** /v1/contents | Read archived pages
[**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages
[**create_monitor**](FarlookApi.md#create_monitor) | **POST** /v1/monitors | Schedule page or site checks
[**data_call**](FarlookApi.md#data_call) | **POST** /v1/data/{platform}/{method} | Call a Farlook Data method
[**data_categories**](FarlookApi.md#data_categories) | **GET** /v1/data/categories | Read Data categories
[**data_method**](FarlookApi.md#data_method) | **GET** /v1/data/methods/{platform}/{method} | Read Data method
[**data_methods**](FarlookApi.md#data_methods) | **GET** /v1/data/methods | Read Data methods
[**data_platform**](FarlookApi.md#data_platform) | **GET** /v1/data/platforms/{platform} | Read Data platform
[**data_platforms**](FarlookApi.md#data_platforms) | **GET** /v1/data/platforms | Read Data platforms
[**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content
[**get_monitor**](FarlookApi.md#get_monitor) | **GET** /v1/monitors/{id} | Inspect a monitor and its pages
[**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result
[**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs
[**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs
[**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs
[**monitor_history**](FarlookApi.md#monitor_history) | **GET** /v1/monitors/{id}/history | Read change history and alert status
[**monitors**](FarlookApi.md#monitors) | **GET** /v1/monitors | List workspace monitors
[**register_webhook**](FarlookApi.md#register_webhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook
[**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report
[**rewind**](FarlookApi.md#rewind) | **POST** /v1/rewind | Inspect page history
[**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web
[**stop_monitor**](FarlookApi.md#stop_monitor) | **DELETE** /v1/monitors/{id} | Stop a monitor and delete its history
[**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance
[**webhook_status**](FarlookApi.md#webhook_status) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status



## auth_status

> models::AuthStatus200Response auth_status()
Check your API key

Verify an active workspace API key and list its permissions. Credits are null without the usage scope.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::AuthStatus200Response**](auth_status_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## batch_extract

> models::Map202Response batch_extract(batch_extract_request, idempotency_key)
Extract a list of public pages

Creates a background job for up to 20 unique public URLs. Returns successful pages and individual failures; poll the job for results.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**batch_extract_request** | [**BatchExtractRequest**](BatchExtractRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Map202Response**](map_202_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## cancel_job

> models::CancelJob200Response cancel_job(id)
Cancel a job

Cancels a pending or running job and refunds its reservation when the transition succeeds. An in-flight upstream call may finish, but its result is discarded. Terminal jobs cannot be cancelled.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Job ID returned by map, crawl, batch extract or research. | [required] |

### Return type

[**models::CancelJob200Response**](cancel_job_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## contents

> models::Contents200Response contents(contents_request, idempotency_key)
Read archived pages

Read up to ten known URLs by a UTC cutoff. Normalized duplicates count once. Check statuses for missing pages. Never contacts the live site. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**contents_request** | [**ContentsRequest**](ContentsRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Contents200Response**](contents_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## crawl

> models::Map202Response crawl(crawl_request, idempotency_key)
Read a bounded set of site pages

Follows same-origin links, deduplicates URLs and keeps successful pages when others fail. max_pages limits attempted pages, not guaranteed successes. Stops starting pages after 120 seconds; an in-flight fetch can finish later. Cancellation is checked between pages.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**crawl_request** | [**CrawlRequest**](CrawlRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Map202Response**](map_202_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_monitor

> models::CreateMonitor201Response create_monitor(create_monitor_request)
Schedule page or site checks

Create up to 10 schedules per workspace. Identical settings return the existing monitor. Failed checks are free.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**create_monitor_request** | [**CreateMonitorRequest**](CreateMonitorRequest.md) |  | [required] |

### Return type

[**models::CreateMonitor201Response**](create_monitor_201_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## data_call

> std::collections::HashMap<String, serde_json::Value> data_call(platform, method, request_body, idempotency_key)
Call a Farlook Data method

Check the scope and availability in GET /v1/data/methods/{platform}/{method}. Only methods marked Available accept live requests. Start allows 50 successful Social requests per workspace per UTC month, including pages. Reuse cursors with the same input. Replays outside the permitted retention period return 409.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** | Platform identifier, e.g. twitter. | [required] |
**method** | **String** | Method identifier, e.g. profile. | [required] |
**request_body** | [**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## data_categories

> std::collections::HashMap<String, serde_json::Value> data_categories(category, platform, q, limit, cursor)
Read Data categories

List the categories visible to this key. Filter by category, platform or search text.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**category** | Option<**String**> | Catalog category. |  |
**platform** | Option<**String**> | Catalog platform. |  |
**q** | Option<**String**> | Catalog q. |  |
**limit** | Option<**i32**> | Catalog limit. |  |
**cursor** | Option<**String**> | Catalog cursor. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## data_method

> std::collections::HashMap<String, serde_json::Value> data_method(platform, method)
Read Data method

Inspect the input and output schemas, page price, limits and examples for one method.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** | Platform identifier. | [required] |
**method** | **String** | Method identifier. | [required] |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## data_methods

> std::collections::HashMap<String, serde_json::Value> data_methods(category, platform, q, limit, cursor)
Read Data methods

Browse method IDs, prices and delivery status. Planned Social schemas may change before release and have no published price. Only verified entries are available.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**category** | Option<**String**> | Catalog category. |  |
**platform** | Option<**String**> | Catalog platform. |  |
**q** | Option<**String**> | Catalog q. |  |
**limit** | Option<**i32**> | Catalog limit. |  |
**cursor** | Option<**String**> | Catalog cursor. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## data_platform

> std::collections::HashMap<String, serde_json::Value> data_platform(platform)
Read Data platform

Look up a platform and its category identifiers. Use the platform filter to list its methods.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**platform** | **String** | Platform identifier. | [required] |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## data_platforms

> std::collections::HashMap<String, serde_json::Value> data_platforms(category, platform, q, limit, cursor)
Read Data platforms

Find platforms by name or identifier.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**category** | Option<**String**> | Catalog category. |  |
**platform** | Option<**String**> | Catalog platform. |  |
**q** | Option<**String**> | Catalog q. |  |
**limit** | Option<**i32**> | Catalog limit. |  |
**cursor** | Option<**String**> | Catalog cursor. |  |

### Return type

[**std::collections::HashMap<String, serde_json::Value>**](serde_json::Value.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## extract

> models::Extract200Response extract(extract_request, idempotency_key)
Turn a page into readable content

Extracts a public page or supported document, including PDFs with a text layer. A configured renderer can retry dynamic pages. Optional schema requests structured JSON after extraction. Browser actions and OCR are unavailable. Set snapshotAsOf for archive-only extraction with optional summary and highlights. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**extract_request** | [**ExtractRequest**](ExtractRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Extract200Response**](extract_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_monitor

> models::GetMonitor200Response get_monitor(id)
Inspect a monitor and its pages

Read the latest status, alert channels and discovered page schedules for a workspace monitor.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Monitor ID returned by creation or listing. | [required] |

### Return type

[**models::GetMonitor200Response**](get_monitor_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## job

> models::Map202Response job(id)
Get a job and its result

Poll this endpoint until status is succeeded, failed or cancelled. The result field appears after success.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Job ID returned by map, crawl, batch extract or research. | [required] |

### Return type

[**models::Map202Response**](map_202_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## jobs

> models::Jobs200Response jobs(limit, cursor, r#type, status)
List background jobs

Lists jobs belonging to the API key’s workspace, newest first.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**limit** | Option<**i32**> | Page size. |  |[default to 50]
**cursor** | Option<**String**> | Use next_cursor from the previous response. Newest records first. |  |
**r#type** | Option<**String**> | Filter by operation. |  |
**status** | Option<**String**> | Filter by job status. |  |

### Return type

[**models::Jobs200Response**](jobs_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## logs

> models::Logs200Response logs(limit, cursor, operation, status_code)
List request logs

Returns workspace request records, newest first. Paginate using next_cursor.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**limit** | Option<**i32**> | Page size. |  |[default to 50]
**cursor** | Option<**String**> | Use next_cursor from the previous response. Newest records first. |  |
**operation** | Option<**String**> | Filter by billed operation. |  |
**status_code** | Option<**i32**> | Filter by HTTP status. |  |

### Return type

[**models::Logs200Response**](logs_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## map

> models::Map202Response map(map_request, idempotency_key)
Discover page and sitemap URLs

Discovers page links and same-origin sitemap URLs, including robots.txt directives and nested sitemaps. Accepts a page or sitemap URL. Returns at most 500 URLs; processes at most 5 sitemap documents and 8 total fetches within 45 seconds. Page links can include external URLs; sitemap fetches stay on the exact origin. Results are bounded, not a guaranteed complete site inventory.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**map_request** | [**MapRequest**](MapRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Map202Response**](map_202_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## monitor_history

> models::MonitorHistory200Response monitor_history(id, before)
Read change history and alert status

Read up to 50 changes per page from the last 365 days, newest first. Use next_before for older changes.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Monitor ID returned by creation or listing. | [required] |
**before** | Option<**i32**> | Exclusive cursor from next_before. |  |

### Return type

[**models::MonitorHistory200Response**](monitor_history_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## monitors

> models::Monitors200Response monitors()
List workspace monitors

Read schedules and their latest check status, ordered by URL.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::Monitors200Response**](monitors_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## register_webhook

> models::WebhookStatus200Response register_webhook(id, register_webhook_request, idempotency_key)
Register a completion webhook

Register one public HTTPS callback per job. A terminal job is delivered with a signed status notification, with up to five attempts.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Job ID returned by map, crawl, batch extract or research. | [required] |
**register_webhook_request** | [**RegisterWebhookRequest**](RegisterWebhookRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::WebhookStatus200Response**](webhook_status_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## research

> models::Map202Response research(research_request, idempotency_key)
Generate a source-linked report

Searches for up to 10 source URLs in either mode, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**research_request** | [**ResearchRequest**](ResearchRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Map202Response**](map_202_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## rewind

> models::Rewind200Response rewind(rewind_request, idempotency_key)
Inspect page history

Read one archived URL with snapshotAsOf. For diff add compareAsOf and formats [\"diff\"]. For recent capture dates use formats [\"timeline\"] alone. Coverage is limited to the three latest eligible collections per cutoff. All plans use the same credit rates. The maximum cost is reserved upfront. Missing pages are free. Local fallbacks have no AI surcharge. See usage.credits for the final cost.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**rewind_request** | [**RewindRequest**](RewindRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Rewind200Response**](rewind_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search

> models::Search200Response search(search_request, idempotency_key)
Find pages across the web

Returns up to 10 ranked search results and formatted excerpts. Basic and advanced use the same backend and price.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**search_request** | [**SearchRequest**](SearchRequest.md) |  | [required] |
**idempotency_key** | Option<**String**> | Use a unique key per logical operation and reuse it for retries with identical input. |  |

### Return type

[**models::Search200Response**](search_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## stop_monitor

> models::StopMonitor200Response stop_monitor(id)
Stop a monitor and delete its history

Permanently delete the schedule, snapshots, history and pending notifications.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Monitor ID returned by creation or listing. | [required] |

### Return type

[**models::StopMonitor200Response**](stop_monitor_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## usage

> models::Usage200Response usage()
Read your workspace balance

Returns the current credit balance, plan and USD balance in integer cents. The workspace is determined by the API key.

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::Usage200Response**](usage_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## webhook_status

> models::WebhookStatus200Response webhook_status(id)
Read webhook delivery status

Read attempts and delivery status for a job in your workspace.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **String** | Job ID returned by map, crawl, batch extract or research. | [required] |

### Return type

[**models::WebhookStatus200Response**](webhook_status_200_response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

