# DownloadReportQuery

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **i64** | The ID of the download to report. Required. | 
**reason** | [**models::DownloadReportReason**](DownloadReportReason.md) | Why the download is reported, one of `not_working`, `malware`, `copyright`, `slow_download`, `illicit_content` or `missing_files`. Required. | 
**comment** | Option<**String**> | More detail about the problem, at most 500 characters. Accented letters are reduced to their base letter and other characters outside plain ASCII are removed. Optional. | [optional]
**r#type** | [**models::DownloadReportType**](DownloadReportType.md) | The download's type, `torrent`, `usenet` or `webdl`. Required. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


