# SearchAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**searchMrd**](SearchAPI.md#searchmrd) | **GET** /search | Search MRD content


# **searchMrd**
```swift
    open class func searchMrd(xMrdScopes: String, filters: [SearchFilter], page: Int? = nil, all: String? = nil, limit: Int? = nil, completion: @escaping (_ data: SearchMrd200Response?, _ error: Error?) -> Void)
```

Search MRD content

Searches indexed MRD content using structured filters. Filter 0 must contain a keyword. Searchable fields are keyword and page description, using either = or LIKE. Indexed filters can be connected using AND, OR, NOT or AND NOT, with NOT converted internally to AND NOT. Results are restricted according to the MRD scopes authorised for the request. By default results are paginated. Supplying the all query parameter disables pagination regardless of the parameter value.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope or scopes to include in global search. Supply one or more OAuth-authorised MRD service scopes, comma-delimited or space-delimited. (default to "aliss")
let filters = [[SearchFilter(keyword: "keyword_example", description: "description_example", _operator: "_operator_example", condition: "")]] // [SearchFilter] | Structured Search filters supplied using indexed bracket notation. Filter 0 must contain keyword, operator and condition. Additional filters must contain operator and condition and may contain keyword, description or both. For example: filters[0][operator]=LIKE&filters[0][keyword]=smoking&filters[0][condition]=AND&filters[1][operator]=LIKE&filters[1][description]=electronic cigarette&filters[1][condition]=. The final filter should normally use an empty condition.
let page = 987 // Int | Page number used when pagination is enabled. The value is cast to an integer by the current implementation. If the resulting value is below 1, page 1 is used. The default is 1. (optional) (default to 1)
let all = "all_example" // String | Disables pagination when this query parameter is present. The current implementation checks only whether the parameter exists; its value is ignored. all=true, all=false and an empty all parameter all enable unpaginated results. Omit the parameter to use pagination. (optional)
let limit = 987 // Int | Requested number of results per page when pagination is enabled. The value is cast to an integer. Values above 100 are reduced to 100. The default is 50. (optional) (default to 50)

// Search MRD content
SearchAPI.searchMrd(xMrdScopes: xMrdScopes, filters: filters, page: page, all: all, limit: limit) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope or scopes to include in global search. Supply one or more OAuth-authorised MRD service scopes, comma-delimited or space-delimited. | [default to &quot;aliss&quot;]
 **filters** | [**[SearchFilter]**](SearchFilter.md) | Structured Search filters supplied using indexed bracket notation. Filter 0 must contain keyword, operator and condition. Additional filters must contain operator and condition and may contain keyword, description or both. For example: filters[0][operator]&#x3D;LIKE&amp;filters[0][keyword]&#x3D;smoking&amp;filters[0][condition]&#x3D;AND&amp;filters[1][operator]&#x3D;LIKE&amp;filters[1][description]&#x3D;electronic cigarette&amp;filters[1][condition]&#x3D;. The final filter should normally use an empty condition. | 
 **page** | **Int** | Page number used when pagination is enabled. The value is cast to an integer by the current implementation. If the resulting value is below 1, page 1 is used. The default is 1. | [optional] [default to 1]
 **all** | **String** | Disables pagination when this query parameter is present. The current implementation checks only whether the parameter exists; its value is ignored. all&#x3D;true, all&#x3D;false and an empty all parameter all enable unpaginated results. Omit the parameter to use pagination. | [optional] 
 **limit** | **Int** | Requested number of results per page when pagination is enabled. The value is cast to an integer. Values above 100 are reduced to 100. The default is 50. | [optional] [default to 50]

### Return type

[**SearchMrd200Response**](SearchMrd200Response.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

