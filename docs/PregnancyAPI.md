# PregnancyAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getPregnancyLevelOne**](PregnancyAPI.md#getpregnancylevelone) | **GET** /pregnancy/{param1} | Retrieve a Pregnancy page
[**getPregnancyLevelThree**](PregnancyAPI.md#getpregnancylevelthree) | **GET** /pregnancy/{param1}/{param2}/{param3} | Retrieve deeply nested Pregnancy content
[**getPregnancyLevelTwo**](PregnancyAPI.md#getpregnancyleveltwo) | **GET** /pregnancy/{param1}/{param2} | Retrieve a Pregnancy subpage
[**getPregnancyRoutes**](PregnancyAPI.md#getpregnancyroutes) | **GET** /pregnancy | Retrieve available Pregnancy routes
[**searchPregnancy**](PregnancyAPI.md#searchpregnancy) | **GET** /pregnancy/search | Search Pregnancy content


# **getPregnancyLevelOne**
```swift
    open class func getPregnancyLevelOne(xMrdScopes: XMrdScopes_getPregnancyLevelOne, param1: String, noHtml: NoHtml_getPregnancyLevelOne? = nil, nhsLinks: NhsLinks_getPregnancyLevelOne? = nil, completion: @escaping (_ data: GetPregnancyLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a Pregnancy page

Returns a first-level Pregnancy route. no_html=true removes HTML markup, while nhs_links=true rewrites eligible MRD API URLs to NHS website URLs. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Pregnancy endpoints. (default to .pregnancy)
let param1 = "param1_example" // String | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve a Pregnancy page
PregnancyAPI.getPregnancyLevelOne(xMrdScopes: xMrdScopes, param1: param1, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Pregnancy endpoints. | [default to .pregnancy]
 **param1** | **String** | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetPregnancyLevelOne200Response**](GetPregnancyLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPregnancyLevelThree**
```swift
    open class func getPregnancyLevelThree(xMrdScopes: XMrdScopes_getPregnancyLevelThree, param1: String, param2: String, param3: String, noHtml: NoHtml_getPregnancyLevelThree? = nil, nhsLinks: NhsLinks_getPregnancyLevelThree? = nil, completion: @escaping (_ data: GetPregnancyLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve deeply nested Pregnancy content

Returns a third-level Pregnancy route. no_html=true removes HTML markup, while nhs_links=true rewrites eligible MRD API URLs to NHS website URLs. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Pregnancy endpoints. (default to .pregnancy)
let param1 = "param1_example" // String | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section.
let param2 = "param2_example" // String | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic.
let param3 = "param3_example" // String | Third Pregnancy route segment identifying a deeply nested Pregnancy page, such as a specific pregnancy week or page within a nested category.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve deeply nested Pregnancy content
PregnancyAPI.getPregnancyLevelThree(xMrdScopes: xMrdScopes, param1: param1, param2: param2, param3: param3, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Pregnancy endpoints. | [default to .pregnancy]
 **param1** | **String** | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section. | 
 **param2** | **String** | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic. | 
 **param3** | **String** | Third Pregnancy route segment identifying a deeply nested Pregnancy page, such as a specific pregnancy week or page within a nested category. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetPregnancyLevelOne200Response**](GetPregnancyLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPregnancyLevelTwo**
```swift
    open class func getPregnancyLevelTwo(xMrdScopes: XMrdScopes_getPregnancyLevelTwo, param1: String, param2: String, noHtml: NoHtml_getPregnancyLevelTwo? = nil, nhsLinks: NhsLinks_getPregnancyLevelTwo? = nil, completion: @escaping (_ data: GetPregnancyLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a Pregnancy subpage

Returns a second-level page within a Pregnancy topic. no_html=true removes HTML markup, while nhs_links=true rewrites eligible MRD API URLs to NHS website URLs. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Pregnancy endpoints. (default to .pregnancy)
let param1 = "param1_example" // String | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section.
let param2 = "param2_example" // String | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve a Pregnancy subpage
PregnancyAPI.getPregnancyLevelTwo(xMrdScopes: xMrdScopes, param1: param1, param2: param2, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Pregnancy endpoints. | [default to .pregnancy]
 **param1** | **String** | First Pregnancy route segment, normally identifying a Pregnancy topic, category or section. | 
 **param2** | **String** | Second Pregnancy route segment, normally identifying a page within a Pregnancy topic. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetPregnancyLevelOne200Response**](GetPregnancyLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPregnancyRoutes**
```swift
    open class func getPregnancyRoutes(xMrdScopes: XMrdScopes_getPregnancyRoutes, completion: @escaping (_ data: PregnancyRoutesResponse?, _ error: Error?) -> Void)
```

Retrieve available Pregnancy routes

Returns the available routes within the NHS Pregnancy dataset.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Pregnancy endpoints. (default to .pregnancy)

// Retrieve available Pregnancy routes
PregnancyAPI.getPregnancyRoutes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Pregnancy endpoints. | [default to .pregnancy]

### Return type

[**PregnancyRoutesResponse**](PregnancyRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchPregnancy**
```swift
    open class func searchPregnancy(xMrdScopes: XMrdScopes_searchPregnancy, filters: [PregnancySearchFilter], noHtml: NoHtml_searchPregnancy? = nil, nhsLinks: NhsLinks_searchPregnancy? = nil, searchAll: SearchAll_searchPregnancy? = nil, completion: @escaping (_ data: [PregnancyData]?, _ error: Error?) -> Void)
```

Search Pregnancy content

Searches the NHS Pregnancy dataset using structured filters. By default each filter searches the page description. When search_all=true, the search additionally checks page-content text and expander-group content. no_html removes HTML markup from returned content and nhs_links rewrites eligible MRD API links to NHS website links.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Pregnancy endpoints. (default to .pregnancy)
let filters = [PregnancySearchFilter(value: "value_example", _operator: "_operator_example", condition: "")] // [PregnancySearchFilter] | Structured Pregnancy search filters supplied using indexed bracket notation, for example filters[0][value]=antenatal appointments&filters[0][operator]=LIKE&filters[0][condition]=. Each filter must contain exactly value, operator and condition.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)
let searchAll = "searchAll_example" // String | When supplied, the search also checks Pregnancy page-content text and expander-group content in addition to the page description. The only accepted value is 'true'. This parameter is only valid on the search endpoint. (optional)

// Search Pregnancy content
PregnancyAPI.searchPregnancy(xMrdScopes: xMrdScopes, filters: filters, noHtml: noHtml, nhsLinks: nhsLinks, searchAll: searchAll) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Pregnancy endpoints. | [default to .pregnancy]
 **filters** | [**[PregnancySearchFilter]**](PregnancySearchFilter.md) | Structured Pregnancy search filters supplied using indexed bracket notation, for example filters[0][value]&#x3D;antenatal appointments&amp;filters[0][operator]&#x3D;LIKE&amp;filters[0][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Pregnancy content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 
 **searchAll** | **String** | When supplied, the search also checks Pregnancy page-content text and expander-group content in addition to the page description. The only accepted value is &#39;true&#39;. This parameter is only valid on the search endpoint. | [optional] 

### Return type

[**[PregnancyData]**](PregnancyData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

