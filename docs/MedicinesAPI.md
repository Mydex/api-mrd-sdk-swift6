# MedicinesAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getMedicineLevelOne**](MedicinesAPI.md#getmedicinelevelone) | **GET** /medicines/{param1} | Retrieve a Medicine page
[**getMedicineLevelThree**](MedicinesAPI.md#getmedicinelevelthree) | **GET** /medicines/{param1}/{param2}/{param3} | Retrieve a page within a nested Medicine
[**getMedicineLevelTwo**](MedicinesAPI.md#getmedicineleveltwo) | **GET** /medicines/{param1}/{param2} | Retrieve a Medicine subpage or nested medicine
[**getMedicinesRoutes**](MedicinesAPI.md#getmedicinesroutes) | **GET** /medicines | Retrieve available Medicines routes
[**searchMedicines**](MedicinesAPI.md#searchmedicines) | **GET** /medicines/search | Search Medicines content


# **getMedicineLevelOne**
```swift
    open class func getMedicineLevelOne(xMrdScopes: XMrdScopes_getMedicineLevelOne, param1: String, noHtml: NoHtml_getMedicineLevelOne? = nil, nhsLinks: NhsLinks_getMedicineLevelOne? = nil, completion: @escaping (_ data: GetMedicineLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a Medicine page

Returns a first-level Medicines page. HTML content is returned by default. no_html removes markup, while nhs_links rewrites eligible MRD links to NHS website links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Medicines endpoints. (default to .medicines)
let param1 = "param1_example" // String | First Medicines route segment, normally identifying a medicine, medicine category or medicine family.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve a Medicine page
MedicinesAPI.getMedicineLevelOne(xMrdScopes: xMrdScopes, param1: param1, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Medicines endpoints. | [default to .medicines]
 **param1** | **String** | First Medicines route segment, normally identifying a medicine, medicine category or medicine family. | 
 **noHtml** | **String** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetMedicineLevelOne200Response**](GetMedicineLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMedicineLevelThree**
```swift
    open class func getMedicineLevelThree(xMrdScopes: XMrdScopes_getMedicineLevelThree, param1: String, param2: String, param3: String, noHtml: NoHtml_getMedicineLevelThree? = nil, nhsLinks: NhsLinks_getMedicineLevelThree? = nil, completion: @escaping (_ data: GetMedicineLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a page within a nested Medicine

Returns a third-level Medicines route. These responses use the same flexible NHS page structure as other Medicines routes and may include nested question and answer content. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Medicines endpoints. (default to .medicines)
let param1 = "param1_example" // String | First Medicines route segment, normally identifying a medicine, medicine category or medicine family.
let param2 = "param2_example" // String | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family.
let param3 = "param3_example" // String | Third Medicines route segment identifying a page within a nested medicine, such as common questions, dosage, side effects or interactions.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve a page within a nested Medicine
MedicinesAPI.getMedicineLevelThree(xMrdScopes: xMrdScopes, param1: param1, param2: param2, param3: param3, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Medicines endpoints. | [default to .medicines]
 **param1** | **String** | First Medicines route segment, normally identifying a medicine, medicine category or medicine family. | 
 **param2** | **String** | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family. | 
 **param3** | **String** | Third Medicines route segment identifying a page within a nested medicine, such as common questions, dosage, side effects or interactions. | 
 **noHtml** | **String** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetMedicineLevelOne200Response**](GetMedicineLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMedicineLevelTwo**
```swift
    open class func getMedicineLevelTwo(xMrdScopes: XMrdScopes_getMedicineLevelTwo, param1: String, param2: String, noHtml: NoHtml_getMedicineLevelTwo? = nil, nhsLinks: NhsLinks_getMedicineLevelTwo? = nil, completion: @escaping (_ data: GetMedicineLevelOne200Response?, _ error: Error?) -> Void)
```

Retrieve a Medicine subpage or nested medicine

Returns a specific page within a medicine, or a medicine nested within a broader medicine family. HTML and link behaviour can be controlled using no_html and nhs_links. A route that does not exist returns an application-level not-found object with HTTP 200.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Medicines endpoints. (default to .medicines)
let param1 = "param1_example" // String | First Medicines route segment, normally identifying a medicine, medicine category or medicine family.
let param2 = "param2_example" // String | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)

// Retrieve a Medicine subpage or nested medicine
MedicinesAPI.getMedicineLevelTwo(xMrdScopes: xMrdScopes, param1: param1, param2: param2, noHtml: noHtml, nhsLinks: nhsLinks) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Medicines endpoints. | [default to .medicines]
 **param1** | **String** | First Medicines route segment, normally identifying a medicine, medicine category or medicine family. | 
 **param2** | **String** | Second Medicines route segment, normally identifying a medicine page or a medicine within a broader medicine family. | 
 **noHtml** | **String** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 

### Return type

[**GetMedicineLevelOne200Response**](GetMedicineLevelOne200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMedicinesRoutes**
```swift
    open class func getMedicinesRoutes(xMrdScopes: XMrdScopes_getMedicinesRoutes, completion: @escaping (_ data: MedicinesRoutesResponse?, _ error: Error?) -> Void)
```

Retrieve available Medicines routes

Returns the available routes within the NHS Medicines dataset.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Medicines endpoints. (default to .medicines)

// Retrieve available Medicines routes
MedicinesAPI.getMedicinesRoutes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Medicines endpoints. | [default to .medicines]

### Return type

[**MedicinesRoutesResponse**](MedicinesRoutesResponse.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchMedicines**
```swift
    open class func searchMedicines(xMrdScopes: XMrdScopes_searchMedicines, filters: [MedicinesSearchFilter], noHtml: NoHtml_searchMedicines? = nil, nhsLinks: NhsLinks_searchMedicines? = nil, searchAll: SearchAll_searchMedicines? = nil, completion: @escaping (_ data: [MedicineData]?, _ error: Error?) -> Void)
```

Search Medicines content

Searches the NHS Medicines dataset using structured filters. By default filters search medicine descriptions. When search_all is enabled, additional searchable page content is included. no_html and nhs_links control content and link formatting.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Medicines endpoints. (default to .medicines)
let filters = [MedicinesSearchFilter(value: "value_example", _operator: "_operator_example", condition: "")] // [MedicinesSearchFilter] | Structured Medicines search filters supplied using indexed bracket notation, for example filters[0][operator]=LIKE&filters[0][value]=rapid acting insulin&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][value]=diabetes&filters[1][condition]=. Each filter must contain exactly value, operator and condition.
let noHtml = "noHtml_example" // String | When supplied, removes HTML markup from content text. The only accepted value is 'true'. Omit the parameter to leave HTML unchanged. (optional)
let nhsLinks = "nhsLinks_example" // String | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is 'true'. Omit the parameter to leave links in their default form. (optional)
let searchAll = "searchAll_example" // String | When supplied, the search also checks additional Medicines page content in addition to medicine descriptions. The only accepted value is 'true'. This parameter is only valid on the search endpoint. (optional)

// Search Medicines content
MedicinesAPI.searchMedicines(xMrdScopes: xMrdScopes, filters: filters, noHtml: noHtml, nhsLinks: nhsLinks, searchAll: searchAll) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Medicines endpoints. | [default to .medicines]
 **filters** | [**[MedicinesSearchFilter]**](MedicinesSearchFilter.md) | Structured Medicines search filters supplied using indexed bracket notation, for example filters[0][operator]&#x3D;LIKE&amp;filters[0][value]&#x3D;rapid acting insulin&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][value]&#x3D;diabetes&amp;filters[1][condition]&#x3D;. Each filter must contain exactly value, operator and condition. | 
 **noHtml** | **String** | When supplied, removes HTML markup from content text. The only accepted value is &#39;true&#39;. Omit the parameter to leave HTML unchanged. | [optional] 
 **nhsLinks** | **String** | When supplied, eligible MRD API links are replaced with their equivalent NHS website links. The only accepted value is &#39;true&#39;. Omit the parameter to leave links in their default form. | [optional] 
 **searchAll** | **String** | When supplied, the search also checks additional Medicines page content in addition to medicine descriptions. The only accepted value is &#39;true&#39;. This parameter is only valid on the search endpoint. | [optional] 

### Return type

[**[MedicineData]**](MedicineData.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

