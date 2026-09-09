# ConditionsAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getConditionLevelOne**](ConditionsAPI.md#getconditionlevelone) | **GET** /conditions/{param1} | Retrieve a first-level Conditions page
[**getConditionLevelThree**](ConditionsAPI.md#getconditionlevelthree) | **GET** /conditions/{param1}/{param2}/{param3} | Retrieve a third-level Conditions page
[**getConditionLevelTwo**](ConditionsAPI.md#getconditionleveltwo) | **GET** /conditions/{param1}/{param2} | Retrieve a second-level Conditions page
[**getConditionRoutes**](ConditionsAPI.md#getconditionroutes) | **GET** /conditions | Retrieve available Conditions routes
[**searchConditions**](ConditionsAPI.md#searchconditions) | **GET** /conditions/search | Search Conditions content


# **getConditionLevelOne**
```swift
    open class func getConditionLevelOne(xMrdScopes: XMrdScopes_getConditionLevelOne, param1: String, noHtml: NoHtml_getConditionLevelOne? = nil, nhsLinks: NhsLinks_getConditionLevelOne? = nil, completion: @escaping (_ data: ConditionResponse?, _ error: Error?) -> Void)
```

Retrieve a first-level Conditions page

Returns a Conditions page identified by one route segment. The response may contain HTML by default. Use no_html to return processed plain text and nhs_links to return eligible original NHS URLs.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Conditions endpoints. (default to .conditions)
let param1 = "param1_example" // String | First Conditions route segment.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

// Retrieve a first-level Conditions page
ConditionsAPI.getConditionLevelOne(xMrdScopes: xMrdScopes, param1: param1, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Conditions endpoints. | [default to .conditions]
 **param1** | **String** | First Conditions route segment. | 
 **noHtml** | **String** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 

### Return type

[**ConditionResponse**](ConditionResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getConditionLevelThree**
```swift
    open class func getConditionLevelThree(xMrdScopes: XMrdScopes_getConditionLevelThree, param1: String, param2: String, param3: String, noHtml: NoHtml_getConditionLevelThree? = nil, nhsLinks: NhsLinks_getConditionLevelThree? = nil, completion: @escaping (_ data: ConditionResponse?, _ error: Error?) -> Void)
```

Retrieve a third-level Conditions page

Returns a Conditions page identified by three route segments. Responses may contain recursively nested web-page elements and video objects.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Conditions endpoints. (default to .conditions)
let param1 = "param1_example" // String | First Conditions route segment.
let param2 = "param2_example" // String | Second Conditions route segment.
let param3 = "param3_example" // String | Third Conditions route segment.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

// Retrieve a third-level Conditions page
ConditionsAPI.getConditionLevelThree(xMrdScopes: xMrdScopes, param1: param1, param2: param2, param3: param3, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Conditions endpoints. | [default to .conditions]
 **param1** | **String** | First Conditions route segment. | 
 **param2** | **String** | Second Conditions route segment. | 
 **param3** | **String** | Third Conditions route segment. | 
 **noHtml** | **String** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 

### Return type

[**ConditionResponse**](ConditionResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getConditionLevelTwo**
```swift
    open class func getConditionLevelTwo(xMrdScopes: XMrdScopes_getConditionLevelTwo, param1: String, param2: String, noHtml: NoHtml_getConditionLevelTwo? = nil, nhsLinks: NhsLinks_getConditionLevelTwo? = nil, completion: @escaping (_ data: ConditionResponse?, _ error: Error?) -> Void)
```

Retrieve a second-level Conditions page

Returns a Conditions page identified by two route segments. The no_html and nhs_links parameters can be used separately or together.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Conditions endpoints. (default to .conditions)
let param1 = "param1_example" // String | First Conditions route segment.
let param2 = "param2_example" // String | Second Conditions route segment.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)

// Retrieve a second-level Conditions page
ConditionsAPI.getConditionLevelTwo(xMrdScopes: xMrdScopes, param1: param1, param2: param2, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Conditions endpoints. | [default to .conditions]
 **param1** | **String** | First Conditions route segment. | 
 **param2** | **String** | Second Conditions route segment. | 
 **noHtml** | **String** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 

### Return type

[**ConditionResponse**](ConditionResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getConditionRoutes**
```swift
    open class func getConditionRoutes(xMrdScopes: XMrdScopes_getConditionRoutes, completion: @escaping (_ data: ConditionsRouteListResponse?, _ error: Error?) -> Void)
```

Retrieve available Conditions routes

Returns absolute URLs for the routes available in the NHS Conditions dataset.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Conditions endpoints. (default to .conditions)

// Retrieve available Conditions routes
ConditionsAPI.getConditionRoutes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Conditions endpoints. | [default to .conditions]

### Return type

[**ConditionsRouteListResponse**](ConditionsRouteListResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchConditions**
```swift
    open class func searchConditions(xMrdScopes: XMrdScopes_searchConditions, filters: [ConditionSearchFilter], noHtml: NoHtml_searchConditions? = nil, nhsLinks: NhsLinks_searchConditions? = nil, searchAll: SearchAll_searchConditions? = nil, completion: @escaping (_ data: ConditionsSearchResponse?, _ error: Error?) -> Void)
```

Search Conditions content

Searches the NHS Conditions dataset. By default the search is performed against page descriptions. When search_all is enabled, page text and expander content are also searched. The no_html option removes HTML from textual content and nhs_links changes eligible MRD URLs to original NHS URLs.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Conditions endpoints. (default to .conditions)
let filters = [ConditionSearchFilter(value: "value_example", _operator: "_operator_example", condition: "condition_example")] // [ConditionSearchFilter] | Structured Conditions search filters supplied using indexed bracket notation, for example filters[0][operator]=LIKE&filters[0][value]=cancer&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][value]=treatment&filters[1][condition]=. Each filter must contain exactly value, operator and condition.
let noHtml = "noHtml_example" // String | Removes HTML markup from returned content. When supplied, this parameter must be set to 'true'. (optional)
let nhsLinks = "nhsLinks_example" // String | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to 'true'. (optional)
let searchAll = "searchAll_example" // String | Extends Conditions search to page-content text and expander content in addition to the default page description. When supplied, this parameter must be set to 'true'. This parameter is only valid on the search endpoint. (optional)

// Search Conditions content
ConditionsAPI.searchConditions(xMrdScopes: xMrdScopes, filters: filters, noHtml: noHtml, nhsLinks: nhsLinks, searchAll: searchAll) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Conditions endpoints. | [default to .conditions]
 **filters** | [**[ConditionSearchFilter]**](ConditionSearchFilter.md) | Structured Conditions search filters supplied using indexed bracket notation, for example filters[0][operator]&#x3D;LIKE&amp;filters[0][value]&#x3D;cancer&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][value]&#x3D;treatment&amp;filters[1][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **String** | Removes HTML markup from returned content. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **nhsLinks** | **String** | Replaces eligible MRD URLs with their NHS website equivalents. When supplied, this parameter must be set to &#39;true&#39;. | [optional] 
 **searchAll** | **String** | Extends Conditions search to page-content text and expander content in addition to the default page description. When supplied, this parameter must be set to &#39;true&#39;. This parameter is only valid on the search endpoint. | [optional] 

### Return type

[**ConditionsSearchResponse**](ConditionsSearchResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

