# \WebDownloadsApi

All URIs are relative to *https://api.torbox.app*

Method | HTTP request | Description
------------- | ------------- | -------------
[**async_create_web_download**](WebDownloadsApi.md#async_create_web_download) | **POST** /v1/api/webdl/asynccreatewebdownload | Async Create Web Download
[**control_web_download**](WebDownloadsApi.md#control_web_download) | **POST** /v1/api/webdl/controlwebdownload | Control Web Download
[**create_web_download**](WebDownloadsApi.md#create_web_download) | **POST** /v1/api/webdl/createwebdownload | Create Web Download
[**edit_web_download_item**](WebDownloadsApi.md#edit_web_download_item) | **PUT** /v1/api/webdl/editwebdownload | Edit Web Download Item
[**get_hoster_list**](WebDownloadsApi.md#get_hoster_list) | **GET** /v1/api/webdl/hosters | Get Hoster List
[**get_web_download**](WebDownloadsApi.md#get_web_download) | **GET** /v1/api/webdl/myitem | Get Web Download
[**get_web_download_cached_availability**](WebDownloadsApi.md#get_web_download_cached_availability) | **GET** /v1/api/webdl/checkcached | Get Web Download Cached Availability
[**get_web_download_cached_availability_batch**](WebDownloadsApi.md#get_web_download_cached_availability_batch) | **POST** /v1/api/webdl/checkcached | Get Web Download Cached Availability Batch
[**get_web_download_list**](WebDownloadsApi.md#get_web_download_list) | **GET** /v1/api/webdl/mylist | Get Web Download List
[**request_web_download_link**](WebDownloadsApi.md#request_web_download_link) | **GET** /v1/api/webdl/requestdl | Request Download Link
[**request_web_download_links_get**](WebDownloadsApi.md#request_web_download_links_get) | **GET** /v1/api/webdl/requestdl/batch | Request Download Links - GET
[**request_web_download_links_post**](WebDownloadsApi.md#request_web_download_links_post) | **POST** /v1/api/webdl/requestdl/batch | Request Download Links - POST



## async_create_web_download

> models::AsyncCreateWebDownloadResponse async_create_web_download(link, password, name, as_queued, add_only_if_cached)
Async Create Web Download

### Overview  Creates a web download asynchronously under your account. Simply send a link to any file on the internet. Once it has been checked, it will begin downloading assuming your account has available active download slots, and they aren't too large.  The request will return instantly, not returning any data other than a success message. This is the same for failures, as they will return the error in the background as a notification, rather than immediately.  ### Rate Limits  This endpoint is rate limited to **60 requests per hour** per API token.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**link** | **String** | An accessible link to any file on the internet. Cannot be a redirection. | [required] |
**password** | Option<**String**> | Password to the file, if the files requires it. Optional. |  |
**name** | Option<**String**> | The name you want the web download to be. Optional. |  |
**as_queued** | Option<**bool**> | Tells TorBox you want this web download instantly queued. Optional. |  |[default to false]
**add_only_if_cached** | Option<**bool**> | Only adds the download if it is cached on TorBox. If not cached, it won't be added. |  |[default to false]

### Return type

[**models::AsyncCreateWebDownloadResponse**](AsyncCreateWebDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## control_web_download

> models::ControlWebDownloadResponse control_web_download(control_web_download)
Control Web Download

### Overview  Controls a web download. By sending the web download's ID and the type of operation you want to perform, it will send that request to the debrid client.  Operations are either:  - **Delete** `deletes the download from the client and your account permanently`   ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**control_web_download** | [**ControlWebDownload**](ControlWebDownload.md) |  | [required] |

### Return type

[**models::ControlWebDownloadResponse**](ControlWebDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_web_download

> models::CreateWebDownloadResponse create_web_download(link, password, name, as_queued, add_only_if_cached, details)
Create Web Download

### Overview  Creates a web download under your account. Simply send a link to any file on the internet. Once it has been checked, it will begin downloading assuming your account has available active download slots, and they aren't too large.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**link** | **String** | An accessible link to any file on the internet. Cannot be a redirection. | [required] |
**password** | Option<**String**> | Password to the file, if the files requires it. Optional. |  |
**name** | Option<**String**> | The name you want the torrent to be. Optional. |  |
**as_queued** | Option<**bool**> | Tells TorBox you want this web download.instantly queued. Optional. |  |[default to false]
**add_only_if_cached** | Option<**bool**> | Only adds the download if it is cached on TorBox. If not cached, it won't be added. |  |[default to false]
**details** | Option<**bool**> | Returns the web download in data.details. A cached add returns the cached item. An uncached add returns what the database has right after the add, or null if it can't be read. Queued adds don't return it. Optional. |  |[default to false]

### Return type

[**models::CreateWebDownloadResponse**](CreateWebDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_web_download_item

> models::EditWebDownloadItemResponse edit_web_download_item(edit_web_download)
Edit Web Download Item

### Overview  Updates a download item based on the item's ID. Sending a PUT request with valid items overwrites the previous items entirely, so use this endpoint with caution. Please make sure to read the restrictions below as they are important.  ### Restrictions  - Does not affect the cached database (or any other user's item).  - Name must pass validation:      - Above 1 character long.      - Below 200 characters long.      - Cannot contain any non-url or non filesystem safe characters. (This is removed automatically).      - Cannot contain any leading or trailing whitespace. You can have spaces in the middle. (This is removed automatically).  - Tags follow the same rules as the name.  - Alternative hashes must be of MD5, SHA1, or SHA256.   ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**edit_web_download** | [**EditWebDownload**](EditWebDownload.md) |  | [required] |

### Return type

[**models::EditWebDownloadItemResponse**](EditWebDownloadItemResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_hoster_list

> models::GetHosterListResponse get_hoster_list()
Get Hoster List

### Overview  A dynamic list of hosters that TorBox is capable of downloading through its paid service.  - **Name** - a clean name for display use, the well known name of the service, should be recognizable to users.  - **Domains** - an array of known domains that the hoster uses. While each may serve a different purpose it is still included.  - **URL** - the main url of the service. This should take you to the home page or a service page of the hoster.  - **Icon** - a square image, usually a favicon or logo, that represents the service, should be recognizable as the hoster's icon.  - **Status** - whether this hoster can be used on TorBox or not at the current time. It is usually a good idea to check this value before submitting a download to TorBox's servers for download.  - **Type** - values are either \"hoster\" or \"stream\". Both do the same thing, but is good to differentiate services used for different things.  - **Note** - a string value (or null) that may give helpful information about the current status or state of a hoster. This can and should be shown to end users.  - **Daily Link Limit** - the number of downloads a user can use per day. As a user submits links, once they hit this number, the API will deny them from adding anymore of this type of link. A zero value means that it is unlimited.  - **Daily Link Used** - the number of downloads a user has already used. Usually zero unless you send authentication to the endpoint. This will return accurate values.  - **Daily Bandwidth Limit** - the value in bytes that a user is allowed to download from this hoster. A zero value means that it is unlimited. It is recommended to use the Daily Link Limit instead.  - **Daily Bandwidth Used** - the value in bytes that a user has already used to download from this hoster. Usually zero unless you send authentication to the endpoint. This will return accurate values.   ### Authorization  Optional authorization. Authorization is not required in this endpoint unless you want to get the user's live data. Requires an API key using the Authorization Bearer Header to get the live and accurate data for **Daily Link Used** and **Daily Bandwidth Used**. 

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::GetHosterListResponse**](GetHosterListResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_web_download

> models::GetWebDownloadResponse get_web_download(id, bypass_cache, files)
Get Web Download

### Overview  Gets one of the user's web downloads by its id. The `data` key is that web download as an object, with the same fields as an item of _Get Web Download List_. A web download that does not exist, or that belongs to another user, answers 404 with `success` true and `data` null.  A field that has no value is `null`. The second example shows as `null` every field of a web download that can be, and inside `files` both `md5` and `opensubtitles_hash` can be `null`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | **i64** | The id of the web download to get. A positive whole number. Required. | [required] |
**bypass_cache** | Option<**bool**> | Allows you to bypass the cached data, and always get fresh information. Optional. |  |[default to false]
**files** | Option<**bool**> | Whether to include the web download's files. With false, `files` and `expires_at` are left out. Default is true. Optional. |  |[default to true]

### Return type

[**models::GetWebDownloadResponse**](GetWebDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_web_download_cached_availability

> models::GetWebDownloadCachedAvailabilityResponse get_web_download_cached_availability(hash, format, list_files, check_cached)
Get Web Download Cached Availability

### Overview  Takes in a list of comma separated usenet hashes and checks if the web download is cached. This endpoint only gets a max of around 100 at a time, due to http limits in queries. If you want to do more, you can simply do more hash queries. Such as: `?hash=XXXX&hash=XXXX&hash=XXXX`  or `?hash=XXXX,XXXX&hash=XXXX&hash=XXXX,XXXX` and this will work too. Performance is very fast. Less than 1 second per 100. Time is approximately O(log n) time for those interested in taking it to its max. That is without caching as well. This endpoint stores a cache for an hour.  You may also pass a `format` parameter with the format you want the data in. Options are either `object` or `list`. You can view examples of both below.  To get the hash of a web download you can read [this document](https://support.torbox.app/en/articles/13681109-technical-getting-hashes-for-searches) for all of the strategies.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**hash** | Option<[**Vec<String>**](String.md)> | The list of web hashes you want to check. Comma seperated. To find the hash, md5 the link. |  |
**format** | Option<**String**> | Format you want the data in. Acceptable is either \"object\" or \"list\". List is the most performant option as it doesn't require modification of the list. |  |[default to object]
**list_files** | Option<**bool**> | Allows you to list the files found inside the cached data. |  |[default to false]
**check_cached** | Option<[**CheckCached**](CheckCached.md)> |  |  |

### Return type

[**models::GetWebDownloadCachedAvailabilityResponse**](GetWebDownloadCachedAvailabilityResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_web_download_cached_availability_batch

> models::GetWebDownloadCachedAvailabilityBatchResponse get_web_download_cached_availability_batch(hash, format, list_files, check_cached)
Get Web Download Cached Availability Batch

### Overview  Takes in a list of comma separated hashes and checks if the torrent is cached. With the POST endpoint you can submit a nearly unlimited hashes compared to the GET endpoint which is limited by url parameters.  Performance is very fast. Less than 1 second per 100. Time is approximately O(log n) time for those interested in taking it to its max. That is without caching as well. This endpoint stores a cache for an hour.  You may also pass a `format` parameter with the format you want the data in. Options are either `object` or `list`. You can view examples of both below.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**hash** | Option<[**Vec<String>**](String.md)> |  |  |
**format** | Option<**String**> | Format you want the data in. Acceptable is either \"object\" or \"list\". List is the most performant option as it doesn't require modification of the list. |  |[default to object]
**list_files** | Option<**bool**> | Allows you to list the files found inside the cached data. |  |[default to false]
**check_cached** | Option<[**CheckCached**](CheckCached.md)> |  |  |

### Return type

[**models::GetWebDownloadCachedAvailabilityBatchResponse**](GetWebDownloadCachedAvailabilityBatchResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_web_download_list

> models::GetWebDownloadListResponse get_web_download_list(id, bypass_cache, offset, limit, files, active, cached, airlocked, has_tags, tag, tag_match, download_state, progress, download_speed, eta, size)
Get Web Download List

### Overview  Gets the user's web download list. This gives you the needed information to perform other usenet actions. Unlike Torrents, this information is updated on its own every 5 seconds for live web downloads.  The `data` key is a list of web downloads. To get one web download by its id, use _Get Web Download_ (`/v1/api/webdl/myitem`). `id` is deprecated: it still answers that one web download as an object, not a list.  A field that has no value is `null`. The second web download of the example shows as `null` every field of a web download that can be, and inside `files` both `md5` and `opensubtitles_hash` can be `null`.  ### Filtering  Every filter is optional. With none set, the list works as before. Several filters combine with AND: a web download is returned only when it matches all of them, for example `?download_state=downloading&size=gt:1073741824`. `offset` and `limit` then page through the matching web downloads.  - Without filters, the list may return one more item than `limit` (`limit + 1`). With a filter set it returns at most `limit` web downloads.  - `tag` can be repeated (`?tag=favorite&tag=important`). With `tag_match=any`, the default, a web download needs at least one of the tags. With `tag_match=all` it needs every one of them. Tags are compared ignoring case.  - `download_state` can be repeated, and matches the whole state exactly, ignoring case. Give the full text, for example `failed (uploading)`: `failed` alone does not match it. Common states are `downloading`, `cached`, `unpacking`, `decrypting`, `validating`, `transcoding`, `processing`, `completed`, `missing`, `expired`, `reported missing`, and failures named after the hoster, such as `failed (Mediafire Download)`.  - The number filters (`progress`, `download_speed`, `eta` and `size`) take `op:number` values, where `op` is `gt` (greater than), `gte` (at least), `lt` (less than), `lte` (at most) or `eq` (equal to). Repeat a filter to combine comparisons: `?eta=gte:60&eta=lt:3600` returns web downloads with an ETA of at least one minute and under one hour. Every comparison must hold. `progress` accepts decimals (`progress=gte:0.5`); the other filters take whole numbers. A web download with no value for the field never matches. `eq` compares decimals exactly, so on `progress` it is meant for `eq:0` and `eq:1`.  - Bounds that contradict each other, such as `progress=gt:0.9&progress=lt:0.1`, return an empty list.  - Filtered results come from a cache and can be up to 300 seconds old, or 3 seconds old with `bypass_cache=true`.  - `id` ignores every filter.  - Torrent-only filters (`private`, `seed`, `has_magnet`, `seeds`, `peers`, `upload_speed`, `ratio`) do not apply here and are ignored.  - A value of the wrong type, such as `size=gt:abc`, `size=100` (no operator), `size=gt:1.5` (a decimal for a whole-number field) or `tag_match=some`, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**id** | Option<**i64**> | Deprecated, use /v1/api/webdl/myitem. Returns that one web download as an object rather than a list. Filters are ignored. Optional. |  |
**bypass_cache** | Option<**bool**> | Allows you to bypass the cached data, and always get fresh information. Useful if constantly querying for fresh download stats. Otherwise, we request that you save our database a few calls. |  |[default to false]
**offset** | Option<**i64**> | Determines the offset of items to get from the database. With filters, it skips that many matching web downloads. Default is 0. Optional. |  |[default to 0]
**limit** | Option<**i64**> | Determines the number of items to recieve per request. Default is 1000. Without filters, up to one more item may be returned. Optional. |  |[default to 1000]
**files** | Option<**bool**> | Exclude files from response. Optional |  |[default to true]
**active** | Option<**bool**> | Shows only active (true) or only inactive (false) downloads. Optional. |  |
**cached** | Option<**bool**> | Shows only cached (true) or only uncached (false) web downloads. Optional. |  |
**airlocked** | Option<**bool**> | Shows only airlocked (true) or only not airlocked (false) web downloads. Optional. |  |
**has_tags** | Option<**bool**> | Shows only web downloads with at least one tag (true), or with no tags (false). Optional. |  |
**tag** | Option<[**Vec<String>**](String.md)> | Shows only web downloads with these tags, ignoring case. Repeat it for several tags. Optional. |  |
**tag_match** | Option<**String**> | How several tags match. `any` (the default) needs one of them, `all` needs every one. Optional. |  |[default to any]
**download_state** | Option<[**Vec<String>**](String.md)> | Shows only web downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. |  |
**progress** | Option<[**Vec<String>**](String.md)> | Shows only web downloads whose progress, from 0 to 1, passes every comparison given. Each value is `op:number`. Repeat it to combine comparisons, for example `progress=gte:0.5&progress=lt:1`. Optional. |  |
**download_speed** | Option<[**Vec<String>**](String.md)> | Shows only web downloads whose download speed, in bytes per second, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. |  |
**eta** | Option<[**Vec<String>**](String.md)> | Shows only web downloads whose ETA, in seconds, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons, for example `eta=gte:60&eta=lt:3600`. Optional. |  |
**size** | Option<[**Vec<String>**](String.md)> | Shows only web downloads whose size, in bytes, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. |  |

### Return type

[**models::GetWebDownloadListResponse**](GetWebDownloadListResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## request_web_download_link

> models::RequestWebDownloadLinkResponse request_web_download_link(token, web_id, file_id, zip_link, user_ip, redirect, append_name)
Request Download Link

### Overview  Requests the download link from the server. Because downloads are metered, TorBox cannot afford to allow free access to the links directly. This endpoint opens the link for 3 hours for downloads. Once a download is started, the user has nearly unlilimited time to download the file. The 1 hour time limit is simply for starting downloads. This prevents long term link sharing.  ### Permalinks  Instead of generating many CDN urls by requesting this endpoint, you can instead create a permalink such as: `https://api.torbox.app/v1/api/torrents/requestdl?token=APIKEY&torrent_id=NUMBER&file_id=NUMBER&redirect=true` and when a user clicks on it, it will automatically redirect them to the CDN link. This saves requests and doesn't abuse the API. Use this method rather than saving CDN links as they are not permanent. To invalidate these permalinks, simply reset your API token or delete the item from your dashboard.  ### Authorization  Requires an API key as a parameter for the `token` parameter. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | Your API Key | [required] |
**web_id** | **i64** | The web download's ID that you want to download | [required] |
**file_id** | Option<**i64**> | The files's ID that you want to download |  |[default to 0]
**zip_link** | Option<**bool**> | If you want a zip link. Required if no file_id. Takes precedence over file_id if both are given. |  |[default to false]
**user_ip** | Option<**String**> | The user's IP to determine the closest CDN. Optional. |  |
**redirect** | Option<**bool**> | If you want to redirect the user to the CDN link. This is useful for creating permalinks so that you can just make this request URL the link. |  |[default to false]
**append_name** | Option<**bool**> | If you want to add the \"filename\" parameter to the returned CDN link. Optional. Default false. |  |[default to false]

### Return type

[**models::RequestWebDownloadLinkResponse**](RequestWebDownloadLinkResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## request_web_download_links_get

> models::RequestWebDownloadLinksGetResponse request_web_download_links_get(token, web_id, file_ids, user_ip, append_name, request_download_batch)
Request Download Links - GET

### Overview  Requests multiple download links from the server. Because downloads are metered, TorBox cannot afford to allow free access to the links directly. This endpoint opens the link for 3 hours for downloads. Once a download is started, the user has nearly unlilimited time to download the file. The 1 hour time limit is simply for starting downloads. This prevents long term link sharing.  ### Authorization  Requires an API key as a parameter for the `token` parameter. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | Your API Key | [required] |
**web_id** | **i64** | The web download's ID that you want to download | [required] |
**file_ids** | Option<[**Vec<i64>**](I64.md)> | The files's ID that you want to download |  |
**user_ip** | Option<**String**> | The user's IP to determine the closest CDN. Optional. |  |
**append_name** | Option<**bool**> | If you want to add the \"filename\" parameter to the returned CDN link. Optional. Default false. |  |[default to false]
**request_download_batch** | Option<[**RequestDownloadBatch**](RequestDownloadBatch.md)> |  |  |

### Return type

[**models::RequestWebDownloadLinksGetResponse**](RequestWebDownloadLinksGetResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## request_web_download_links_post

> models::RequestWebDownloadLinksPostResponse request_web_download_links_post(token, web_id, file_ids, user_ip, append_name, request_download_batch)
Request Download Links - POST

### Overview  Requests multiple download links from the server. Because downloads are metered, TorBox cannot afford to allow free access to the links directly. This endpoint opens the link for 3 hours for downloads. Once a download is started, the user has nearly unlilimited time to download the file. The 1 hour time limit is simply for starting downloads. This prevents long term link sharing.  ### Authorization  Requires an API key as a parameter for the `token` parameter. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**token** | **String** | Your API Key | [required] |
**web_id** | **i64** | The web downloads' ID that you want to download | [required] |
**file_ids** | Option<[**Vec<i64>**](I64.md)> |  |  |
**user_ip** | Option<**String**> | The user's IP to determine the closest CDN. Optional. |  |
**append_name** | Option<**bool**> | If you want to add the \"filename\" parameter to the returned CDN link. Optional. Default false. |  |[default to false]
**request_download_batch** | Option<[**RequestDownloadBatch**](RequestDownloadBatch.md)> |  |  |

### Return type

[**models::RequestWebDownloadLinksPostResponse**](RequestWebDownloadLinksPostResponse.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

