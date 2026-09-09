# LivewellAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getLivewellLevelOne**](LivewellAPI.md#getlivewelllevelone) | **GET** /live-well/{param-1} | Retrieve a first-level Live Well page
[**getLivewellLevelThree**](LivewellAPI.md#getlivewelllevelthree) | **GET** /live-well/{param-1}/{param-2}/{param-3} | Retrieve a third-level Live Well page
[**getLivewellLevelTwo**](LivewellAPI.md#getlivewellleveltwo) | **GET** /live-well/{param-1}/{param-2} | Retrieve a second-level Live Well page
[**getLivewellRoutes**](LivewellAPI.md#getlivewellroutes) | **GET** /live-well | Retrieve available Live Well routes
[**searchLivewell**](LivewellAPI.md#searchlivewell) | **GET** /live-well/search | Search Live Well content


# **getLivewellLevelOne**
```swift
    open class func getLivewellLevelOne(xMrdScopes: XMrdScopes_getLivewellLevelOne, param1: String, noHtml: NoHtml_getLivewellLevelOne? = nil, nhsLinks: NhsLinks_getLivewellLevelOne? = nil, completion: @escaping (_ data: GetLivewellLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a first-level Live Well page

Returns a first-level Live Well route. no_html removes HTML markup and nhs_links rewrites eligible MRD links to NHS website links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Live Well endpoints. (default to .liveWell)
let param1 = "param1_example" // String | First Live Well route segment, normally identifying a top-level topic or category.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

// Retrieve a first-level Live Well page
LivewellAPI.getLivewellLevelOne(xMrdScopes: xMrdScopes, param1: param1, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **String** | MRD service scope required for Live Well endpoints. | [default to .liveWell]
 **param1** | **String** | First Live Well route segment, normally identifying a top-level topic or category. | 
 **noHtml** | **String** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 

### Return type

[**GetLivewellLevelOne200Response**](GetLivewellLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getLivewellLevelThree**
```swift
    open class func getLivewellLevelThree(xMrdScopes: XMrdScopes_getLivewellLevelThree, param1: String, param2: String, param3: String, noHtml: NoHtml_getLivewellLevelThree? = nil, nhsLinks: NhsLinks_getLivewellLevelThree? = nil, completion: @escaping (_ data: GetLivewellLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a third-level Live Well page

Returns deeply nested Live Well content. The response uses the same flexible NHS page structure as first-level and second-level routes. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Live Well endpoints. (default to .liveWell)
let param1 = "param1_example" // String | First Live Well route segment, normally identifying a top-level topic or category.
let param2 = "param2_example" // String | Second Live Well route segment, normally identifying a category or page within a top-level topic.
let param3 = "param3_example" // String | Third Live Well route segment, normally identifying a deeply nested page within a Live Well category.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

// Retrieve a third-level Live Well page
LivewellAPI.getLivewellLevelThree(xMrdScopes: xMrdScopes, param1: param1, param2: param2, param3: param3, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **String** | MRD service scope required for Live Well endpoints. | [default to .liveWell]
 **param1** | **String** | First Live Well route segment, normally identifying a top-level topic or category. | 
 **param2** | **String** | Second Live Well route segment, normally identifying a category or page within a top-level topic. | 
 **param3** | **String** | Third Live Well route segment, normally identifying a deeply nested page within a Live Well category. | 
 **noHtml** | **String** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 

### Return type

[**GetLivewellLevelOne200Response**](GetLivewellLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getLivewellLevelTwo**
```swift
    open class func getLivewellLevelTwo(xMrdScopes: XMrdScopes_getLivewellLevelTwo, param1: String, param2: String, noHtml: NoHtml_getLivewellLevelTwo? = nil, nhsLinks: NhsLinks_getLivewellLevelTwo? = nil, completion: @escaping (_ data: GetLivewellLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a second-level Live Well page

Returns a second-level page or category within a Live Well topic. HTML and link behaviour can be controlled using no_html and nhs_links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Live Well endpoints. (default to .liveWell)
let param1 = "param1_example" // String | First Live Well route segment, normally identifying a top-level topic or category.
let param2 = "param2_example" // String | Second Live Well route segment, normally identifying a category or page within a top-level topic.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

// Retrieve a second-level Live Well page
LivewellAPI.getLivewellLevelTwo(xMrdScopes: xMrdScopes, param1: param1, param2: param2, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **String** | MRD service scope required for Live Well endpoints. | [default to .liveWell]
 **param1** | **String** | First Live Well route segment, normally identifying a top-level topic or category. | 
 **param2** | **String** | Second Live Well route segment, normally identifying a category or page within a top-level topic. | 
 **noHtml** | **String** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 

### Return type

[**GetLivewellLevelOne200Response**](GetLivewellLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getLivewellRoutes**
```swift
    open class func getLivewellRoutes(xMrdScopes: XMrdScopes_getLivewellRoutes, completion: @escaping (_ data: LivewellRoutesResponse?, _ error: Error?) -> Void)
```

Retrieve available Live Well routes

Returns the available routes within the NHS Live Well dataset.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Live Well endpoints. (default to .liveWell)

// Retrieve available Live Well routes
LivewellAPI.getLivewellRoutes(xMrdScopes: xMrdScopes) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **String** | MRD service scope required for Live Well endpoints. | [default to .liveWell]

### Return type

[**LivewellRoutesResponse**](LivewellRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchLivewell**
```swift
    open class func searchLivewell(xMrdScopes: XMrdScopes_searchLivewell, filters: [LivewellSearchFilter], noHtml: NoHtml_searchLivewell? = nil, nhsLinks: NhsLinks_searchLivewell? = nil, searchAll: SearchAll_searchLivewell? = nil, completion: @escaping (_ data: [LivewellData]?, _ error: Error?) -> Void)
```

Search Live Well content

Searches the NHS Live Well dataset using structured filters. By default filters search page descriptions. When search_all is enabled, page-content text is also searched.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Live Well endpoints. (default to .liveWell)
let filters = [LivewellSearchFilter(value: "value_example", _operator: "_operator_example", condition: "")] // [LivewellSearchFilter] | Structured Live Well search filters supplied using indexed bracket notation, for example filters[0][operator]=LIKE&filters[0][value]=healthy eating&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][value]=diet&filters[1][condition]=. Each filter must contain exactly value, operator and condition.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)
let searchAll = "searchAll_example" // String | Extends Live Well search to page-content text in addition to the default page description. When supplied, this parameter must be set to 'true'. This parameter is only valid on the search endpoint. (optional)

// Search Live Well content
LivewellAPI.searchLivewell(xMrdScopes: xMrdScopes, filters: filters, noHtml: noHtml, nhsLinks: nhsLinks, searchAll: searchAll) { (response, error) in
    guard error == nil else {
        print(error)
        return
    }

    if (response) {
        dump(response)
    }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **xMrdScopes** | **String** | MRD service scope required for Live Well endpoints. | [default to .liveWell]
 **filters** | [**[LivewellSearchFilter]**](LivewellSearchFilter.md) | Structured Live Well search filters supplied using indexed bracket notation, for example filters[0][operator]&#x3D;LIKE&amp;filters[0][value]&#x3D;healthy eating&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][value]&#x3D;diet&amp;filters[1][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **String** | Removes HTML markup from returned Live Well content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD API links with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **searchAll** | **String** | Extends Live Well search to page-content text in addition to the default page description. When supplied, this parameter must be set to &#39;true&#39;. This parameter is only valid on the search endpoint. | [optional] 

### Return type

[**[LivewellData]**](LivewellData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

