# ALISSAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**countAlissServices**](ALISSAPI.md#countalissservices) | **GET** /aliss/get-services/search/count | Count matching ALISS services
[**getAlissAccessibilityFeatures**](ALISSAPI.md#getalissaccessibilityfeatures) | **GET** /aliss/accessibility-features | Retrieve ALISS accessibility features
[**getAlissCategories**](ALISSAPI.md#getalisscategories) | **GET** /aliss/categories | Retrieve ALISS categories
[**getAlissCommunityGroups**](ALISSAPI.md#getalisscommunitygroups) | **GET** /aliss/community-groups | Retrieve ALISS community groups
[**getAlissOrganisations**](ALISSAPI.md#getalissorganisations) | **GET** /aliss/organisations | Retrieve ALISS organisations
[**getAlissServiceAreas**](ALISSAPI.md#getalissserviceareas) | **GET** /aliss/service-areas | Retrieve ALISS service areas
[**getAlissServicesByIds**](ALISSAPI.md#getalissservicesbyids) | **GET** /aliss/get-services/{service-ids} | Retrieve ALISS services by ID
[**searchAlissServices**](ALISSAPI.md#searchalissservices) | **GET** /aliss/get-services/search | Search ALISS services


# **countAlissServices**
```swift
    open class func countAlissServices(xMrdScopes: XMrdScopes_countAlissServices, filters: SearchAlissServicesFiltersParameter? = nil, completion: @escaping (_ data: [AlissServiceCount]?, _ error: Error?) -> Void)
```

Count matching ALISS services

Returns the number of distinct ALISS services matching the supplied structured filters.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)
let filters = searchAlissServices_filters_parameter(services: [AlissServicesFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], organisations: [AlissOrganisationsFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], categories: [AlissCategoriesFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], serviceAreas: [AlissServiceAreasFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], locations: [AlissLocationsFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], accessibilityFeatures: [AlissAccessibilityFeaturesFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], communityGroups: [AlissCommunityGroupsFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")]) // SearchAlissServicesFiltersParameter | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. (optional)

// Count matching ALISS services
ALISSAPI.countAlissServices(xMrdScopes: xMrdScopes, filters: filters) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]
 **filters** | [**SearchAlissServicesFiltersParameter**](.md) | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. | [optional] 

### Return type

[**[AlissServiceCount]**](AlissServiceCount.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAlissAccessibilityFeatures**
```swift
    open class func getAlissAccessibilityFeatures(xMrdScopes: XMrdScopes_getAlissAccessibilityFeatures, completion: @escaping (_ data: [AlissNamedSlugItem]?, _ error: Error?) -> Void)
```

Retrieve ALISS accessibility features

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)

// Retrieve ALISS accessibility features
ALISSAPI.getAlissAccessibilityFeatures(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]

### Return type

[**[AlissNamedSlugItem]**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAlissCategories**
```swift
    open class func getAlissCategories(xMrdScopes: XMrdScopes_getAlissCategories, completion: @escaping (_ data: [AlissNamedSlugItem]?, _ error: Error?) -> Void)
```

Retrieve ALISS categories

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)

// Retrieve ALISS categories
ALISSAPI.getAlissCategories(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]

### Return type

[**[AlissNamedSlugItem]**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAlissCommunityGroups**
```swift
    open class func getAlissCommunityGroups(xMrdScopes: XMrdScopes_getAlissCommunityGroups, completion: @escaping (_ data: [AlissNamedSlugItem]?, _ error: Error?) -> Void)
```

Retrieve ALISS community groups

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)

// Retrieve ALISS community groups
ALISSAPI.getAlissCommunityGroups(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]

### Return type

[**[AlissNamedSlugItem]**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAlissOrganisations**
```swift
    open class func getAlissOrganisations(xMrdScopes: XMrdScopes_getAlissOrganisations, completion: @escaping (_ data: [AlissNamedSlugItem]?, _ error: Error?) -> Void)
```

Retrieve ALISS organisations

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)

// Retrieve ALISS organisations
ALISSAPI.getAlissOrganisations(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]

### Return type

[**[AlissNamedSlugItem]**](AlissNamedSlugItem.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAlissServiceAreas**
```swift
    open class func getAlissServiceAreas(xMrdScopes: XMrdScopes_getAlissServiceAreas, completion: @escaping (_ data: [AlissServiceAreaReference]?, _ error: Error?) -> Void)
```

Retrieve ALISS service areas

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)

// Retrieve ALISS service areas
ALISSAPI.getAlissServiceAreas(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]

### Return type

[**[AlissServiceAreaReference]**](AlissServiceAreaReference.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAlissServicesByIds**
```swift
    open class func getAlissServicesByIds(xMrdScopes: XMrdScopes_getAlissServicesByIds, serviceIds: String, orderBy: OrderBy_getAlissServicesByIds? = nil, order: Order_getAlissServicesByIds? = nil, geojson: Bool? = nil, format: Format_getAlissServicesByIds? = nil, completion: @escaping (_ data: [AlissService]?, _ error: Error?) -> Void)
```

Retrieve ALISS services by ID

Retrieves one or more services using a comma-separated list of service IDs.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)
let serviceIds = "serviceIds_example" // String | One or more comma-separated ALISS service IDs.
let orderBy = "orderBy_example" // String | Field used to order matching services. (optional) (default to .servicesPeriodId)
let order = "order_example" // String | Direction used to order matching services. (optional) (default to .asc)
let geojson = false // Bool | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. (optional) (default to false)
let format = "format_example" // String | Response format. (optional) (default to .json)

// Retrieve ALISS services by ID
ALISSAPI.getAlissServicesByIds(xMrdScopes: xMrdScopes, serviceIds: serviceIds, orderBy: orderBy, order: order, geojson: geojson, format: format) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]
 **serviceIds** | **String** | One or more comma-separated ALISS service IDs. | 
 **orderBy** | **String** | Field used to order matching services. | [optional] [default to .servicesPeriodId]
 **order** | **String** | Direction used to order matching services. | [optional] [default to .asc]
 **geojson** | **Bool** | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. | [optional] [default to false]
 **format** | **String** | Response format. | [optional] [default to .json]

### Return type

[**[AlissService]**](AlissService.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchAlissServices**
```swift
    open class func searchAlissServices(xMrdScopes: XMrdScopes_searchAlissServices, filters: SearchAlissServicesFiltersParameter? = nil, orderBy: OrderBy_searchAlissServices? = nil, order: Order_searchAlissServices? = nil, limit: Int? = nil, after: String? = nil, before: String? = nil, geojson: Bool? = nil, format: Format_searchAlissServices? = nil, completion: @escaping (_ data: [AlissService]?, _ error: Error?) -> Void)
```

Search ALISS services

Searches ALISS services using structured filters, ordering and keyset pagination.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for ALISS endpoints. (default to .aliss)
let filters = searchAlissServices_filters_parameter(services: [AlissServicesFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], organisations: [AlissOrganisationsFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], categories: [AlissCategoriesFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], serviceAreas: [AlissServiceAreasFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], locations: [AlissLocationsFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], accessibilityFeatures: [AlissAccessibilityFeaturesFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")], communityGroups: [AlissCommunityGroupsFilter(field: "field_example", value: "value_example", _operator: "_operator_example", condition: "condition_example")]) // SearchAlissServicesFiltersParameter | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. (optional)
let orderBy = "orderBy_example" // String | Field used to order matching services. (optional) (default to .servicesPeriodId)
let order = "order_example" // String | Direction used to order matching services. (optional) (default to .asc)
let limit = 987 // Int | Maximum number of services to return. The API defaults to 20 and rejects values greater than 100. (optional) (default to 20)
let after = "after_example" // String | Keyset pagination value used to retrieve records after the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. (optional)
let before = "before_example" // String | Keyset pagination value used to retrieve records before the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. (optional)
let geojson = false // Bool | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. (optional) (default to false)
let format = "format_example" // String | Response format. (optional) (default to .json)

// Search ALISS services
ALISSAPI.searchAlissServices(xMrdScopes: xMrdScopes, filters: filters, orderBy: orderBy, order: order, limit: limit, after: after, before: before, geojson: geojson, format: format) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for ALISS endpoints. | [default to .aliss]
 **filters** | [**SearchAlissServicesFiltersParameter**](.md) | Structured filters used to search ALISS services. Supported datasets are services, organisations, categories, service_areas, locations, accessibility_features and community_groups. Each filter requires field, value and operator. Every filter except the final filter must also contain condition. | [optional] 
 **orderBy** | **String** | Field used to order matching services. | [optional] [default to .servicesPeriodId]
 **order** | **String** | Direction used to order matching services. | [optional] [default to .asc]
 **limit** | **Int** | Maximum number of services to return. The API defaults to 20 and rejects values greater than 100. | [optional] [default to 20]
 **after** | **String** | Keyset pagination value used to retrieve records after the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. | [optional] 
 **before** | **String** | Keyset pagination value used to retrieve records before the supplied position. Only alphanumeric characters, commas, hyphens, underscores and spaces are accepted. | [optional] 
 **geojson** | **Bool** | Controls whether GeoJSON is included with service-area data. The API accepts true or false case-insensitively. | [optional] [default to false]
 **format** | **String** | Response format. | [optional] [default to .json]

### Return type

[**[AlissService]**](AlissService.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

