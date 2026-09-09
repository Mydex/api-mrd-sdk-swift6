# CountriesAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getAllCountries**](CountriesAPI.md#getallcountries) | **GET** /countries | Retrieve all countries
[**getCountryByCca2**](CountriesAPI.md#getcountrybycca2) | **GET** /countries/{cca2} | Retrieve a country by CCA2 code


# **getAllCountries**
```swift
    open class func getAllCountries(xMrdScopes: XMrdScopes_getAllCountries, filters: [Filters_getAllCountries]? = nil, completion: @escaping (_ data: GetAllCountries200Response?, _ error: Error?) -> Void)
```

Retrieve all countries

Returns all available countries. Without filters, the model returns the complete country list inside an additional outer array. When filters are supplied, the response is the filtered country list directly.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Countries endpoints. (default to .countries)
let filters = ["filters_example"] // Set<String> | Country fields to include in the response. The API accepts comma-separated values such as filters=region,subregion,idd and PHP-style array values such as filters[]=capital&filters[]=maps. Duplicate filters are removed. (optional)

// Retrieve all countries
CountriesAPI.getAllCountries(xMrdScopes: xMrdScopes, filters: filters) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Countries endpoints. | [default to .countries]
 **filters** | [**Set&lt;String&gt;**](String.md) | Country fields to include in the response. The API accepts comma-separated values such as filters&#x3D;region,subregion,idd and PHP-style array values such as filters[]&#x3D;capital&amp;filters[]&#x3D;maps. Duplicate filters are removed. | [optional] 

### Return type

[**GetAllCountries200Response**](GetAllCountries200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCountryByCca2**
```swift
    open class func getCountryByCca2(xMrdScopes: XMrdScopes_getCountryByCca2, cca2: String, filters: [Filters_getCountryByCca2]? = nil, completion: @escaping (_ data: GetCountryByCca2200Response?, _ error: Error?) -> Void)
```

Retrieve a country by CCA2 code

Returns the country matching the supplied lookup value. The value is converted to uppercase before lookup. Without filters, a matching country is returned inside an array. With filters, the filtered country object is returned directly. An unknown value returns an empty array.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Countries endpoints. (default to .countries)
let cca2 = "cca2_example" // String | Country CCA2 lookup value. The supplied value is converted to uppercase before the database lookup. For example, ad is looked up as AD.
let filters = ["filters_example"] // Set<String> | Country fields to include in the response. The API accepts comma-separated values such as filters=region,subregion,idd and PHP-style array values such as filters[]=capital&filters[]=maps. Duplicate filters are removed. (optional)

// Retrieve a country by CCA2 code
CountriesAPI.getCountryByCca2(xMrdScopes: xMrdScopes, cca2: cca2, filters: filters) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Countries endpoints. | [default to .countries]
 **cca2** | **String** | Country CCA2 lookup value. The supplied value is converted to uppercase before the database lookup. For example, ad is looked up as AD. | 
 **filters** | [**Set&lt;String&gt;**](String.md) | Country fields to include in the response. The API accepts comma-separated values such as filters&#x3D;region,subregion,idd and PHP-style array values such as filters[]&#x3D;capital&amp;filters[]&#x3D;maps. Duplicate filters are removed. | [optional] 

### Return type

[**GetCountryByCca2200Response**](GetCountryByCca2200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

