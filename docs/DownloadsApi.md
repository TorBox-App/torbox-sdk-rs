# \DownloadsApi

All URIs are relative to *https://api.torbox.app*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_download_list**](DownloadsApi.md#get_download_list) | **GET** /v1/api/downloads/mylist | Get Download List
[**report_download**](DownloadsApi.md#report_download) | **POST** /v1/api/downloads/report | Report Download
[**search_downloads**](DownloadsApi.md#search_downloads) | **GET** /v1/api/downloads/search | Search Downloads



## get_download_list

> models::GetDownloadListResponse get_download_list(bypass_cache, offset, limit, files, active, cached, airlocked, has_tags, tag, tag_match, download_state, progress, download_speed, eta, size, r#type, torrent_id, usenet_id, webdl_id)
Get Download List

### Overview  Gets the user's torrents, usenet downloads and web downloads in one list, newest first. Each item has the same fields as in the list of its own type (Get Torrent List, Get Usenet List, Get Web Download List), plus `download_type`, which is `torrent`, `usenet` or `webdl`, and minus a few that are left out: `auth_id` and `server` on every item, `long_term_seeding` and `download_path` on torrents, and `download_id` on usenet and web downloads. Unlike those lists, `files` defaults to false here, so items leave out `files` and `expires_at` unless you send `files=true`. Web downloads are spelled `webdl` here, in `download_type` and in the `type` filter.  ### Order and paging  Items are sorted by `created_at`, newest first. Items created at the same moment are ordered by type (torrents, then usenet downloads, then web downloads), then by `id`, highest first. Torrents with no `created_at` come last. `offset` and `limit` page through the sorted list, and a response holds at most `limit` items. The list is read live, so it always shows the current state of each download.  ### Filtering  Every filter is optional. Several filters combine with AND: an item is returned only when it matches all of them, for example `?type=torrent&type=usenet&cached=true`. `offset` and `limit` then page through the matching items.  - `type` can be repeated, and keeps only those download types.  - `torrent_id`, `usenet_id` and `webdl_id` can each be repeated, and limit the list to the items they name: `?torrent_id=5&torrent_id=9&usenet_id=12` returns at most those three items. Types with no ids given are left out. Ids that don't exist, or that belong to another user, are simply missing from the list. They combine with every other filter, so `?type=usenet&torrent_id=5` returns an empty list.  - `tag` can be repeated (`?tag=favorite&tag=important`). With `tag_match=any`, the default, an item needs at least one of the tags. With `tag_match=all` it needs every one of them. Tags are compared ignoring case.  - `download_state` can be repeated, and matches the whole state exactly, ignoring case. Give the full text, for example `failed (uploading)`: `failed` alone does not match it. The states differ by type; see the list endpoint of each type for its common states.  - The number filters (`progress`, `download_speed`, `eta` and `size`) take `op:number` values, where `op` is `gt` (greater than), `gte` (at least), `lt` (less than), `lte` (at most) or `eq` (equal to). Repeat a filter to combine comparisons: `?eta=gte:60&eta=lt:3600` returns items with an ETA of at least one minute and under one hour. Every comparison must hold. `progress` accepts decimals (`progress=gte:0.5`); the other filters take whole numbers. An item with no value for the field never matches. `eq` compares decimals exactly, so on `progress` it is meant for `eq:0` and `eq:1`.  - Bounds that contradict each other, such as `progress=gt:0.9&progress=lt:0.1`, return an empty list.  - Torrent-only filters (`private`, `seed`, `has_magnet`, `seeds`, `peers`, `upload_speed`, `ratio`) are not available here and are ignored. Use Get Torrent List for them.  - A value of the wrong type, such as `size=gt:abc`, `size=100` (no operator), `size=gt:1.5` (a decimal for a whole-number field), `type=webdownload` or `tag_match=some`, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**bypass_cache** | Option<**bool**> | Accept cached data only if it is at most 3 seconds old. |  |[default to false]
**offset** | Option<**i64**> | Determines how many matching items to skip. Default is 0. Optional. |  |[default to 0]
**limit** | Option<**i64**> | Determines the number of items to recieve per request. Default is 1000. Optional. |  |[default to 1000]
**files** | Option<**bool**> | Include each item's `files` and `expires_at`. Default is false, so the list leaves them out unless you set `files=true`. Optional. |  |[default to false]
**active** | Option<**bool**> | Shows only active (true) or only inactive (false) downloads. Optional. |  |
**cached** | Option<**bool**> | Shows only cached (true) or only uncached (false) downloads. Optional. |  |
**airlocked** | Option<**bool**> | Shows only airlocked (true) or only not airlocked (false) downloads. Optional. |  |
**has_tags** | Option<**bool**> | Shows only downloads with at least one tag (true), or with no tags (false). Optional. |  |
**tag** | Option<[**Vec<String>**](String.md)> | Shows only downloads with these tags, ignoring case. Repeat it for several tags. Optional. |  |
**tag_match** | Option<**String**> | How several tags match. `any` (the default) needs one of them, `all` needs every one. Optional. |  |[default to any]
**download_state** | Option<[**Vec<String>**](String.md)> | Shows only downloads in one of these download states. Exact match, ignoring case. Repeat it for several states. Optional. |  |
**progress** | Option<[**Vec<String>**](String.md)> | Shows only downloads whose progress, from 0 to 1, passes every comparison given. Each value is `op:number`. Repeat it to combine comparisons, for example `progress=gte:0.5&progress=lt:1`. Optional. |  |
**download_speed** | Option<[**Vec<String>**](String.md)> | Shows only downloads whose download speed, in bytes per second, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. |  |
**eta** | Option<[**Vec<String>**](String.md)> | Shows only downloads whose ETA, in seconds, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons, for example `eta=gte:60&eta=lt:3600`. Optional. |  |
**size** | Option<[**Vec<String>**](String.md)> | Shows only downloads whose size, in bytes, passes every comparison given. Each value is `op:number`, with a whole number. Repeat it to combine comparisons. Optional. |  |
**r#type** | Option<[**Vec<String>**](String.md)> | Shows only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. |  |
**torrent_id** | Option<[**Vec<i64>**](I64.md)> | Shows only the torrents with these ids. Repeat it for several ids. Optional. |  |
**usenet_id** | Option<[**Vec<i64>**](I64.md)> | Shows only the usenet downloads with these ids. Repeat it for several ids. Optional. |  |
**webdl_id** | Option<[**Vec<i64>**](I64.md)> | Shows only the web downloads with these ids. Repeat it for several ids. Optional. |  |

### Return type

[**models::GetDownloadListResponse**](GetDownloadListResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## report_download

> models::ReportDownloadResponse report_download(download_report_query)
Report Download

### Overview  Reports one of the user's downloads to the TorBox Safety team, for example because it contains malware, is missing files or does not work. The download is named by its `id` and `type`, and must belong to the user: an ID that does not exist, or that belongs to another user, returns a 404 `ITEM_NOT_FOUND`.  A user can have one open report per download. While an earlier report of the same download by the same user is still pending, another report returns a 409 `DUPLICATE_ITEM` and nothing is saved, whatever its reason. Once the TorBox Safety team has approved or rejected that report, the download can be reported again.  ### Reasons  `reason` must be one of:  - `not_working`  - `malware`  - `copyright`  - `slow_download`  - `illicit_content`  - `missing_files`  `reason` and `type` ignore case. Any other value, or a `comment` longer than 500 characters, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**download_report_query** | [**DownloadReportQuery**](DownloadReportQuery.md) |  | [required] |

### Return type

[**models::ReportDownloadResponse**](ReportDownloadResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## search_downloads

> models::SearchDownloadsResponse search_downloads(query, offset, limit, files, r#type, cached, tag)
Search Downloads

### Overview  Searches the user's torrents, usenet downloads and web downloads by name and by file name, and returns the matches newest first. The items have the same fields and the same order as in Get Download List: each has `download_type` (`torrent`, `usenet` or `webdl`), and `files` defaults to false, so items leave out `files` and `expires_at` unless you send `files=true`. Nothing is cached, so results always show the current state of each download.  ### How the query matches  - `query` is split into words on whitespace. Every word must appear, in any order, and case is ignored.  - A word matches any part of the text, as a plain substring. Dots, dashes and underscores are ordinary characters, not word breaks, and `%` and `_` match only themselves.  - An item matches when its name holds every word, or when the file name of one of its files holds every word.  - Only the file's own name is searched, not its folder. Downloads with many files that are stored as a single zip only have that zip's name, `{name}.zip`, to match.  - Hashes, links, paths and tags are not searched. Use `tag` to narrow by tag.  - `query` must have 1 to 200 characters after trimming spaces, and at most 10 different words. Otherwise, or when `query` is missing, the response is a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Filtering and paging  - `type` can be repeated, and keeps only those download types.  - `cached` keeps only cached (true) or uncached (false) items.  - `tag` can be repeated (`?tag=favorite&tag=important`), and keeps items with at least one of the tags, ignoring case.  - Filters combine with the query by AND. `offset` and `limit` then page through the matches, and a response holds at most `limit` items.  - A value of the wrong type, such as `type=webdownload` or `cached=maybe`, returns a 422 `VALIDATION_ERROR`, with each problem in `data`.  ### Authorization  Requires an API key using the Authorization Bearer Header. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**query** | **String** | The words to find in the download's name or in one of its file names, ignoring case. Every word must appear. 1 to 200 characters and at most 10 words. Required. | [required] |
**offset** | Option<**i64**> | Determines how many matching items to skip. Default is 0. Optional. |  |[default to 0]
**limit** | Option<**i64**> | Determines the number of items to receive per request. Default is 1000. Optional. |  |[default to 1000]
**files** | Option<**bool**> | Include each item's `files` and `expires_at`. Default is false, so the results leave them out unless you set `files=true`. Optional. |  |[default to false]
**r#type** | Option<[**Vec<String>**](String.md)> | Searches only these download types, `torrent`, `usenet` or `webdl`. Repeat it for several types. Optional. |  |
**cached** | Option<**bool**> | Shows only cached (true) or only uncached (false) downloads. Optional. |  |
**tag** | Option<[**Vec<String>**](String.md)> | Shows only downloads with at least one of these tags, ignoring case. Repeat it for several tags. Optional. |  |

### Return type

[**models::SearchDownloadsResponse**](SearchDownloadsResponse.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

