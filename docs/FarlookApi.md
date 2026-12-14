# \FarlookApi

All URIs are relative to *https://farlook.invalid*

Method | HTTP request | Description
------------- | ------------- | -------------
[**batch_extract**](FarlookApi.md#batch_extract) | **POST** /v1/batch-extract | Extract a list of public pages
[**cancel_job**](FarlookApi.md#cancel_job) | **POST** /v1/jobs/{id}/cancel | Cancel a job
[**crawl**](FarlookApi.md#crawl) | **POST** /v1/crawl | Read a bounded set of site pages
[**extract**](FarlookApi.md#extract) | **POST** /v1/extract | Turn a page into readable content
[**job**](FarlookApi.md#job) | **GET** /v1/jobs/{id} | Get a job and its result
[**jobs**](FarlookApi.md#jobs) | **GET** /v1/jobs | List background jobs
[**logs**](FarlookApi.md#logs) | **GET** /v1/logs | List request logs
[**map**](FarlookApi.md#map) | **POST** /v1/map | Discover page and sitemap URLs
[**register_webhook**](FarlookApi.md#register_webhook) | **POST** /v1/jobs/{id}/webhook | Register a completion webhook
[**research**](FarlookApi.md#research) | **POST** /v1/research | Generate a source-linked report
[**search**](FarlookApi.md#search) | **POST** /v1/search | Find pages across the web
[**usage**](FarlookApi.md#usage) | **GET** /v1/usage | Read your workspace balance
[**webhook_status**](FarlookApi.md#webhook_status) | **GET** /v1/jobs/{id}/webhook | Read webhook delivery status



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


## extract

> models::Extract200Response extract(extract_request, idempotency_key)
Turn a page into readable content

Fetches one public HTML page and extracts its main content. Optional schema requests structured JSON from the configured model. No JavaScript rendering, browser interactions, PDF/OCR or external-provider fallback.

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

Searches for up to 10 source URLs for mini or 20 for pro, then extracts their main text before report generation. The maximum is reserved upfront; unused credits are returned after settlement. Up to four extractions run concurrently within a 120-second source budget. Failed sources are excluded and listed in source_errors; if none succeed, the job fails and its reservation is refunded. The model receives at most 6,000 characters per successful page. evidence_type is extracted_pages. Citation identifiers are checked; this is not independent fact verification or iterative research.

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


## search

> models::Search200Response search(search_request, idempotency_key)
Find pages across the web

Returns ranked search results and formatted search excerpts. Basic and advanced use the same backend. Requested results are billed in blocks of ten.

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

