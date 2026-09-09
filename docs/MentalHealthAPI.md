# MentalHealthAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getMentalHealthLevelFour**](MentalHealthAPI.md#getmentalhealthlevelfour) | **GET** /mental-health/{param1}/{param2}/{param3}/{param4} | Retrieve deeply nested Mental Health content
[**getMentalHealthLevelOne**](MentalHealthAPI.md#getmentalhealthlevelone) | **GET** /mental-health/{param1} | Retrieve a Mental Health page
[**getMentalHealthLevelThree**](MentalHealthAPI.md#getmentalhealthlevelthree) | **GET** /mental-health/{param1}/{param2}/{param3} | Retrieve nested Mental Health content
[**getMentalHealthLevelTwo**](MentalHealthAPI.md#getmentalhealthleveltwo) | **GET** /mental-health/{param1}/{param2} | Retrieve a Mental Health subcategory
[**getMentalHealthRoutes**](MentalHealthAPI.md#getmentalhealthroutes) | **GET** /mental-health | Retrieve available Mental Health routes
[**searchMentalHealth**](MentalHealthAPI.md#searchmentalhealth) | **GET** /mental-health/search | Search Mental Health content


# **getMentalHealthLevelFour**
```swift
    open class func getMentalHealthLevelFour(xMrdScopes: XMrdScopes_getMentalHealthLevelFour, param1: String, param2: String, param3: String, param4: String, noHtml: NoHtml_getMentalHealthLevelFour? = nil, nhsLinks: NhsLinks_getMentalHealthLevelFour? = nil, completion: @escaping (_ data: GetMentalHealthLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve deeply nested Mental Health content

Returns a fourth-level Mental Health route. no_html=true removes HTML markup and nhs_links=true rewrites eligible MRD API links to NHS website links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Mental Health endpoints. (default to .mentalHealth)
let param1 = "param1_example" // String | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
let param2 = "param2_example" // String | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic.
let param3 = "param3_example" // String | Third Mental Health route segment identifying a nested Mental Health page.
let param4 = "param4_example" // String | Fourth Mental Health route segment identifying deeply nested Mental Health content.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve deeply nested Mental Health content
MentalHealthAPI.getMentalHealthLevelFour(xMrdScopes: xMrdScopes, param1: param1, param2: param2, param3: param3, param4: param4, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Mental Health endpoints. | [default to .mentalHealth]
 **param1** | **String** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 
 **param2** | **String** | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic. | 
 **param3** | **String** | Third Mental Health route segment identifying a nested Mental Health page. | 
 **param4** | **String** | Fourth Mental Health route segment identifying deeply nested Mental Health content. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMentalHealthLevelOne**
```swift
    open class func getMentalHealthLevelOne(xMrdScopes: XMrdScopes_getMentalHealthLevelOne, param1: String, noHtml: NoHtml_getMentalHealthLevelOne? = nil, nhsLinks: NhsLinks_getMentalHealthLevelOne? = nil, completion: @escaping (_ data: GetMentalHealthLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a Mental Health page

Returns a first-level Mental Health route. no_html=true removes HTML markup and nhs_links=true rewrites eligible MRD API links to NHS website links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Mental Health endpoints. (default to .mentalHealth)
let param1 = "param1_example" // String | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve a Mental Health page
MentalHealthAPI.getMentalHealthLevelOne(xMrdScopes: xMrdScopes, param1: param1, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Mental Health endpoints. | [default to .mentalHealth]
 **param1** | **String** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMentalHealthLevelThree**
```swift
    open class func getMentalHealthLevelThree(xMrdScopes: XMrdScopes_getMentalHealthLevelThree, param1: String, param2: String, param3: String, noHtml: NoHtml_getMentalHealthLevelThree? = nil, nhsLinks: NhsLinks_getMentalHealthLevelThree? = nil, completion: @escaping (_ data: GetMentalHealthLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve nested Mental Health content

Returns a third-level Mental Health page. no_html=true removes HTML markup and nhs_links=true rewrites eligible MRD API links to NHS website links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Mental Health endpoints. (default to .mentalHealth)
let param1 = "param1_example" // String | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
let param2 = "param2_example" // String | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic.
let param3 = "param3_example" // String | Third Mental Health route segment identifying a nested Mental Health page.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve nested Mental Health content
MentalHealthAPI.getMentalHealthLevelThree(xMrdScopes: xMrdScopes, param1: param1, param2: param2, param3: param3, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Mental Health endpoints. | [default to .mentalHealth]
 **param1** | **String** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 
 **param2** | **String** | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic. | 
 **param3** | **String** | Third Mental Health route segment identifying a nested Mental Health page. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMentalHealthLevelTwo**
```swift
    open class func getMentalHealthLevelTwo(xMrdScopes: XMrdScopes_getMentalHealthLevelTwo, param1: String, param2: String, noHtml: NoHtml_getMentalHealthLevelTwo? = nil, nhsLinks: NhsLinks_getMentalHealthLevelTwo? = nil, completion: @escaping (_ data: GetMentalHealthLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a Mental Health subcategory

Returns a second-level Mental Health route. no_html=true removes HTML markup and nhs_links=true rewrites eligible MRD API links to NHS website links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Mental Health endpoints. (default to .mentalHealth)
let param1 = "param1_example" // String | First Mental Health route segment, normally identifying a Mental Health topic, category or section.
let param2 = "param2_example" // String | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve a Mental Health subcategory
MentalHealthAPI.getMentalHealthLevelTwo(xMrdScopes: xMrdScopes, param1: param1, param2: param2, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Mental Health endpoints. | [default to .mentalHealth]
 **param1** | **String** | First Mental Health route segment, normally identifying a Mental Health topic, category or section. | 
 **param2** | **String** | Second Mental Health route segment, normally identifying a category or page within a Mental Health topic. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetMentalHealthLevelOne200Response**](GetMentalHealthLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMentalHealthRoutes**
```swift
    open class func getMentalHealthRoutes(xMrdScopes: XMrdScopes_getMentalHealthRoutes, completion: @escaping (_ data: MentalHealthRoutesResponse?, _ error: Error?) -> Void)
```

Retrieve available Mental Health routes

Returns the available routes within the NHS Mental Health dataset.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Mental Health endpoints. (default to .mentalHealth)

// Retrieve available Mental Health routes
MentalHealthAPI.getMentalHealthRoutes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Mental Health endpoints. | [default to .mentalHealth]

### Return type

[**MentalHealthRoutesResponse**](MentalHealthRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchMentalHealth**
```swift
    open class func searchMentalHealth(xMrdScopes: XMrdScopes_searchMentalHealth, filters: [MentalHealthSearchFilter], noHtml: NoHtml_searchMentalHealth? = nil, nhsLinks: NhsLinks_searchMentalHealth? = nil, searchAll: SearchAll_searchMentalHealth? = nil, completion: @escaping (_ data: [MentalHealthData]?, _ error: Error?) -> Void)
```

Search Mental Health content

Searches the NHS Mental Health dataset using structured filters. By default filters search the page description. search_all=true additionally searches page-content text and expander-group content.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Mental Health endpoints. (default to .mentalHealth)
let filters = [MentalHealthSearchFilter(value: "value_example", _operator: "_operator_example", condition: "")] // [MentalHealthSearchFilter] | Structured Mental Health search filters supplied using indexed bracket notation, for example filters[0][value]=depression&filters[0][operator]=LIKE&filters[0][condition]=. Each filter must contain value, operator and condition. By default the search checks the page description. search_all=true additionally searches page-content text and expander-group content.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is 'true'. Omit the parameter to retain HTML. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)
let searchAll = "searchAll_example" // String | When supplied, the search also checks page-content text and expander-group content in addition to the page description. The only accepted value is 'true'. This parameter is only valid on the search endpoint. (optional)

// Search Mental Health content
MentalHealthAPI.searchMentalHealth(xMrdScopes: xMrdScopes, filters: filters, noHtml: noHtml, nhsLinks: nhsLinks, searchAll: searchAll) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Mental Health endpoints. | [default to .mentalHealth]
 **filters** | [**[MentalHealthSearchFilter]**](MentalHealthSearchFilter.md) | Structured Mental Health search filters supplied using indexed bracket notation, for example filters[0][value]&#x3D;depression&amp;filters[0][operator]&#x3D;LIKE&amp;filters[0][condition]&#x3D;. Each filter must contain value, operator and condition. By default the search checks the page description. search_all&#x3D;true additionally searches page-content text and expander-group content. | 
 **noHtml** | **String** | When supplied, removes HTML markup from returned Mental Health content. The only accepted value is &#39;true&#39;. Omit the parameter to retain HTML. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 
 **searchAll** | **String** | When supplied, the search also checks page-content text and expander-group content in addition to the page description. The only accepted value is &#39;true&#39;. This parameter is only valid on the search endpoint. | [optional] 

### Return type

[**[MentalHealthData]**](MentalHealthData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

