# ValidationsAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getValidationLookupValues**](ValidationsAPI.md#getvalidationlookupvalues) | **GET** /validations/lookup/{field_name} | Retrieve allowed values for a lookup field
[**getValidationMdsAllDatasetsAndFields**](ValidationsAPI.md#getvalidationmdsalldatasetsandfields) | **GET** /validations/mds/all-datasets-and-fields | Retrieve all MDS datasets with extended field information
[**getValidationMdsDatasetFieldTypes**](ValidationsAPI.md#getvalidationmdsdatasetfieldtypes) | **GET** /validations/mds/dataset/{dataset}/fieldtypes | Retrieve field types for an MDS dataset
[**getValidationMdsDatasetFields**](ValidationsAPI.md#getvalidationmdsdatasetfields) | **GET** /validations/mds/dataset/{dataset} | Retrieve full field definitions for an MDS dataset
[**getValidationMdsDatasets**](ValidationsAPI.md#getvalidationmdsdatasets) | **GET** /validations/mds/datasets | Retrieve MDS datasets
[**getValidationMdsDatasetsAndFields**](ValidationsAPI.md#getvalidationmdsdatasetsandfields) | **GET** /validations/mds/datasets-and-fields | Retrieve MDS datasets and basic field information
[**getValidationMdsDatasetsByOneStatus**](ValidationsAPI.md#getvalidationmdsdatasetsbyonestatus) | **GET** /validations/mds/datasets/{status1} | Retrieve MDS datasets by one status
[**getValidationMdsDatasetsByThreeStatuses**](ValidationsAPI.md#getvalidationmdsdatasetsbythreestatuses) | **GET** /validations/mds/datasets/{status1}/{status2}/{status3} | Retrieve MDS datasets by three statuses
[**getValidationMdsDatasetsByTwoStatuses**](ValidationsAPI.md#getvalidationmdsdatasetsbytwostatuses) | **GET** /validations/mds/datasets/{status1}/{status2} | Retrieve MDS datasets by two statuses
[**getValidationMdsDatasetsByType**](ValidationsAPI.md#getvalidationmdsdatasetsbytype) | **GET** /validations/mds/datasets/type/{type} | Retrieve MDS datasets by type
[**getValidationMdsFieldType**](ValidationsAPI.md#getvalidationmdsfieldtype) | **GET** /validations/mds/field/type/{field} | Retrieve an MDS field&#39;s data type
[**getValidationMdsSummary**](ValidationsAPI.md#getvalidationmdssummary) | **GET** /validations/mds/summary | Retrieve an MDS summary
[**getValidationMtsFeatureByName**](ValidationsAPI.md#getvalidationmtsfeaturebyname) | **GET** /validations/mts/features/{feature} | Retrieve an MTS feature by name
[**getValidationMtsFeatures**](ValidationsAPI.md#getvalidationmtsfeatures) | **GET** /validations/mts/features | Retrieve all MTS features
[**getValidationMtsFeaturesByGroup**](ValidationsAPI.md#getvalidationmtsfeaturesbygroup) | **GET** /validations/mts/features/group/{group} | Retrieve MTS features by group
[**getValidationMtsTemplateByModule**](ValidationsAPI.md#getvalidationmtstemplatebymodule) | **GET** /validations/mts/templates/{template}/{module} | Retrieve an MTS template module
[**getValidationMtsTemplateByName**](ValidationsAPI.md#getvalidationmtstemplatebyname) | **GET** /validations/mts/templates/{template} | Retrieve MTS template records by template name
[**getValidationMtsTemplateBySubsection**](ValidationsAPI.md#getvalidationmtstemplatebysubsection) | **GET** /validations/mts/templates/{template}/{module}/{subsection} | Retrieve an MTS template subsection
[**getValidationMtsTemplates**](ValidationsAPI.md#getvalidationmtstemplates) | **GET** /validations/mts/templates | Retrieve all MTS template records
[**searchValidationMdsFields**](ValidationsAPI.md#searchvalidationmdsfields) | **GET** /validations/mds/search/{search} | Search MDS field names
[**validateLookupValue**](ValidationsAPI.md#validatelookupvalue) | **GET** /validations/lookup/{field_name}/{user_input} | Validate a value against a lookup field


# **getValidationLookupValues**
```swift
    open class func getValidationLookupValues(fieldName: FieldName_getValidationLookupValues, completion: @escaping (_ data: LookupAllowedValuesResponse?, _ error: Error?) -> Void)
```

Retrieve allowed values for a lookup field

Returns allowed values from the requested validation lookup. Most lookup tables return an array of strings. Structured lookup tables such as race_ethnicity return an array of objects. The field name must map to a supported lu_<field_name> lookup table; country is additionally supported from the Countries database.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let fieldName = "fieldName_example" // String | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here.

// Retrieve allowed values for a lookup field
ValidationsAPI.getValidationLookupValues(fieldName: fieldName) { (response, error) in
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
 **fieldName** | **String** | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here. | 

### Return type

[**LookupAllowedValuesResponse**](LookupAllowedValuesResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsAllDatasetsAndFields**
```swift
    open class func getValidationMdsAllDatasetsAndFields(completion: @escaping (_ data: [String: [MdsAllDatasetWithFields]]?, _ error: Error?) -> Void)
```

Retrieve all MDS datasets with extended field information

Returns all published datasets grouped dynamically by dataset status. Each dataset includes its PDS file type, derived deployment environment and extended information for its published fields.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient


// Retrieve all MDS datasets with extended field information
ValidationsAPI.getValidationMdsAllDatasetsAndFields() { (response, error) in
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
This endpoint does not need any parameter.

### Return type

[**[String: [MdsAllDatasetWithFields]]**](Array.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasetFieldTypes**
```swift
    open class func getValidationMdsDatasetFieldTypes(dataset: String, completion: @escaping (_ data: [String: MdsFieldType]?, _ error: Error?) -> Void)
```

Retrieve field types for an MDS dataset

Returns an object keyed by field machine name containing the field name, display name and data type for fields belonging to the requested dataset.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let dataset = "dataset_example" // String | MDS dataset machine name.

// Retrieve field types for an MDS dataset
ValidationsAPI.getValidationMdsDatasetFieldTypes(dataset: dataset) { (response, error) in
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
 **dataset** | **String** | MDS dataset machine name. | 

### Return type

[**[String: MdsFieldType]**](MdsFieldType.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasetFields**
```swift
    open class func getValidationMdsDatasetFields(dataset: String, completion: @escaping (_ data: [String: MdsFieldDetails]?, _ error: Error?) -> Void)
```

Retrieve full field definitions for an MDS dataset

Returns an object keyed by field machine name containing extended definitions for published fields belonging to the requested dataset.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let dataset = "dataset_example" // String | MDS dataset machine name.

// Retrieve full field definitions for an MDS dataset
ValidationsAPI.getValidationMdsDatasetFields(dataset: dataset) { (response, error) in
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
 **dataset** | **String** | MDS dataset machine name. | 

### Return type

[**[String: MdsFieldDetails]**](MdsFieldDetails.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasets**
```swift
    open class func getValidationMdsDatasets(completion: @escaping (_ data: [MdsDatasetSummary]?, _ error: Error?) -> Void)
```

Retrieve MDS datasets

Returns published MDS datasets including their machine name, display name and status.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient


// Retrieve MDS datasets
ValidationsAPI.getValidationMdsDatasets() { (response, error) in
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
This endpoint does not need any parameter.

### Return type

[**[MdsDatasetSummary]**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasetsAndFields**
```swift
    open class func getValidationMdsDatasetsAndFields(completion: @escaping (_ data: [String: [MdsDatasetWithFields]]?, _ error: Error?) -> Void)
```

Retrieve MDS datasets and basic field information

Returns published datasets grouped dynamically by dataset status. Each dataset contains its machine name, display name, status, PDS file type and a map of published fields containing field name, display name and data type.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient


// Retrieve MDS datasets and basic field information
ValidationsAPI.getValidationMdsDatasetsAndFields() { (response, error) in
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
This endpoint does not need any parameter.

### Return type

[**[String: [MdsDatasetWithFields]]**](Array.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasetsByOneStatus**
```swift
    open class func getValidationMdsDatasetsByOneStatus(status1: Status1_getValidationMdsDatasetsByOneStatus, completion: @escaping (_ data: [MdsDatasetSummary]?, _ error: Error?) -> Void)
```

Retrieve MDS datasets by one status

Returns published datasets matching the supplied dataset status.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let status1 = "status1_example" // String | First MDS dataset status to include.

// Retrieve MDS datasets by one status
ValidationsAPI.getValidationMdsDatasetsByOneStatus(status1: status1) { (response, error) in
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
 **status1** | **String** | First MDS dataset status to include. | 

### Return type

[**[MdsDatasetSummary]**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasetsByThreeStatuses**
```swift
    open class func getValidationMdsDatasetsByThreeStatuses(status1: Status1_getValidationMdsDatasetsByThreeStatuses, status2: Status2_getValidationMdsDatasetsByThreeStatuses, status3: Status3_getValidationMdsDatasetsByThreeStatuses, completion: @escaping (_ data: [MdsDatasetSummary]?, _ error: Error?) -> Void)
```

Retrieve MDS datasets by three statuses

Returns published datasets matching any of the supplied dataset statuses.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let status1 = "status1_example" // String | First MDS dataset status to include.
let status2 = "status2_example" // String | Second MDS dataset status to include.
let status3 = "status3_example" // String | Third MDS dataset status to include.

// Retrieve MDS datasets by three statuses
ValidationsAPI.getValidationMdsDatasetsByThreeStatuses(status1: status1, status2: status2, status3: status3) { (response, error) in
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
 **status1** | **String** | First MDS dataset status to include. | 
 **status2** | **String** | Second MDS dataset status to include. | 
 **status3** | **String** | Third MDS dataset status to include. | 

### Return type

[**[MdsDatasetSummary]**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasetsByTwoStatuses**
```swift
    open class func getValidationMdsDatasetsByTwoStatuses(status1: Status1_getValidationMdsDatasetsByTwoStatuses, status2: Status2_getValidationMdsDatasetsByTwoStatuses, completion: @escaping (_ data: [MdsDatasetSummary]?, _ error: Error?) -> Void)
```

Retrieve MDS datasets by two statuses

Returns published datasets matching either of the supplied dataset statuses.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let status1 = "status1_example" // String | First MDS dataset status to include.
let status2 = "status2_example" // String | Second MDS dataset status to include.

// Retrieve MDS datasets by two statuses
ValidationsAPI.getValidationMdsDatasetsByTwoStatuses(status1: status1, status2: status2) { (response, error) in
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
 **status1** | **String** | First MDS dataset status to include. | 
 **status2** | **String** | Second MDS dataset status to include. | 

### Return type

[**[MdsDatasetSummary]**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsDatasetsByType**
```swift
    open class func getValidationMdsDatasetsByType(type: ModelType_getValidationMdsDatasetsByType, completion: @escaping (_ data: [MdsDatasetSummary]?, _ error: Error?) -> Void)
```

Retrieve MDS datasets by type

Returns published datasets belonging to the requested public dataset type. metadata is mapped internally to JSON and transactional is mapped internally to SQLite.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let type = "type_example" // String | Public dataset type. metadata maps to JSON-backed datasets and transactional maps to SQLite-backed datasets.

// Retrieve MDS datasets by type
ValidationsAPI.getValidationMdsDatasetsByType(type: type) { (response, error) in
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
 **type** | **String** | Public dataset type. metadata maps to JSON-backed datasets and transactional maps to SQLite-backed datasets. | 

### Return type

[**[MdsDatasetSummary]**](MdsDatasetSummary.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsFieldType**
```swift
    open class func getValidationMdsFieldType(field: String, completion: @escaping (_ data: MdsFieldTypeResponse?, _ error: Error?) -> Void)
```

Retrieve an MDS field's data type

Returns the field machine name, display name and data type for the requested MDS field.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let field = "field_example" // String | MDS field machine name.

// Retrieve an MDS field's data type
ValidationsAPI.getValidationMdsFieldType(field: field) { (response, error) in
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
 **field** | **String** | MDS field machine name. | 

### Return type

[**MdsFieldTypeResponse**](MdsFieldTypeResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMdsSummary**
```swift
    open class func getValidationMdsSummary(completion: @escaping (_ data: MdsSummaryResponse?, _ error: Error?) -> Void)
```

Retrieve an MDS summary

Returns counts of published datasets, published live datasets and published fields. The current API serializes these database count values as strings.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient


// Retrieve an MDS summary
ValidationsAPI.getValidationMdsSummary() { (response, error) in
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
This endpoint does not need any parameter.

### Return type

[**MdsSummaryResponse**](MdsSummaryResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMtsFeatureByName**
```swift
    open class func getValidationMtsFeatureByName(feature: String, completion: @escaping (_ data: [MtsFeatureRecord]?, _ error: Error?) -> Void)
```

Retrieve an MTS feature by name

Returns records whose feature_name matches the supplied feature name.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let feature = "feature_example" // String | Mydex Template System feature name. The endpoint matches this value against feature_name.

// Retrieve an MTS feature by name
ValidationsAPI.getValidationMtsFeatureByName(feature: feature) { (response, error) in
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
 **feature** | **String** | Mydex Template System feature name. The endpoint matches this value against feature_name. | 

### Return type

[**[MtsFeatureRecord]**](MtsFeatureRecord.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMtsFeatures**
```swift
    open class func getValidationMtsFeatures(completion: @escaping (_ data: [MtsFeatureRecord]?, _ error: Error?) -> Void)
```

Retrieve all MTS features

Returns all Mydex Template System feature records.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient


// Retrieve all MTS features
ValidationsAPI.getValidationMtsFeatures() { (response, error) in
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
This endpoint does not need any parameter.

### Return type

[**[MtsFeatureRecord]**](MtsFeatureRecord.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMtsFeaturesByGroup**
```swift
    open class func getValidationMtsFeaturesByGroup(group: String, completion: @escaping (_ data: [MtsFeatureRecord]?, _ error: Error?) -> Void)
```

Retrieve MTS features by group

Returns records whose feature_group matches the supplied feature group name.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let group = "group_example" // String | Mydex Template System feature group name. The endpoint matches this value against feature_group.

// Retrieve MTS features by group
ValidationsAPI.getValidationMtsFeaturesByGroup(group: group) { (response, error) in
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
 **group** | **String** | Mydex Template System feature group name. The endpoint matches this value against feature_group. | 

### Return type

[**[MtsFeatureRecord]**](MtsFeatureRecord.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMtsTemplateByModule**
```swift
    open class func getValidationMtsTemplateByModule(template: String, module: String, completion: @escaping (_ data: [MtsTemplateRecord]?, _ error: Error?) -> Void)
```

Retrieve an MTS template module

Returns records whose template_name and module_name match the supplied values.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let template = "template_example" // String | Mydex Template System template name. The endpoint matches this value against template_name.
let module = "module_example" // String | Mydex Template System module name. The endpoint matches this value against module_name.

// Retrieve an MTS template module
ValidationsAPI.getValidationMtsTemplateByModule(template: template, module: module) { (response, error) in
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
 **template** | **String** | Mydex Template System template name. The endpoint matches this value against template_name. | 
 **module** | **String** | Mydex Template System module name. The endpoint matches this value against module_name. | 

### Return type

[**[MtsTemplateRecord]**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMtsTemplateByName**
```swift
    open class func getValidationMtsTemplateByName(template: String, completion: @escaping (_ data: [MtsTemplateRecord]?, _ error: Error?) -> Void)
```

Retrieve MTS template records by template name

Returns records whose template_name matches the supplied template name.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let template = "template_example" // String | Mydex Template System template name. The endpoint matches this value against template_name.

// Retrieve MTS template records by template name
ValidationsAPI.getValidationMtsTemplateByName(template: template) { (response, error) in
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
 **template** | **String** | Mydex Template System template name. The endpoint matches this value against template_name. | 

### Return type

[**[MtsTemplateRecord]**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMtsTemplateBySubsection**
```swift
    open class func getValidationMtsTemplateBySubsection(template: String, module: String, subsection: String, completion: @escaping (_ data: [MtsTemplateRecord]?, _ error: Error?) -> Void)
```

Retrieve an MTS template subsection

Returns records whose template_name, module_name and module_subsection match the supplied values.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let template = "template_example" // String | Mydex Template System template name. The endpoint matches this value against template_name.
let module = "module_example" // String | Mydex Template System module name. The endpoint matches this value against module_name.
let subsection = "subsection_example" // String | Mydex Template System module subsection name. The endpoint matches this value against module_subsection.

// Retrieve an MTS template subsection
ValidationsAPI.getValidationMtsTemplateBySubsection(template: template, module: module, subsection: subsection) { (response, error) in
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
 **template** | **String** | Mydex Template System template name. The endpoint matches this value against template_name. | 
 **module** | **String** | Mydex Template System module name. The endpoint matches this value against module_name. | 
 **subsection** | **String** | Mydex Template System module subsection name. The endpoint matches this value against module_subsection. | 

### Return type

[**[MtsTemplateRecord]**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getValidationMtsTemplates**
```swift
    open class func getValidationMtsTemplates(completion: @escaping (_ data: [MtsTemplateRecord]?, _ error: Error?) -> Void)
```

Retrieve all MTS template records

Returns all records from the Mydex Template System templates_features table, including template, module, subsection and route information.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient


// Retrieve all MTS template records
ValidationsAPI.getValidationMtsTemplates() { (response, error) in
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
This endpoint does not need any parameter.

### Return type

[**[MtsTemplateRecord]**](MtsTemplateRecord.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchValidationMdsFields**
```swift
    open class func searchValidationMdsFields(search: String, completion: @escaping (_ data: MdsFieldSearchResponse?, _ error: Error?) -> Void)
```

Search MDS field names

Searches published MDS field machine names for values containing the supplied search term.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let search = "search_example" // String | Partial field machine name used to search published MDS fields.

// Search MDS field names
ValidationsAPI.searchValidationMdsFields(search: search) { (response, error) in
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
 **search** | **String** | Partial field machine name used to search published MDS fields. | 

### Return type

[**MdsFieldSearchResponse**](MdsFieldSearchResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validateLookupValue**
```swift
    open class func validateLookupValue(fieldName: FieldName_validateLookupValue, userInput: String, completion: @escaping (_ data: LookupValidationResponse?, _ error: Error?) -> Void)
```

Validate a value against a lookup field

Checks whether the supplied value matches an allowed value associated with the requested lookup. Matching is case-insensitive because the endpoint converts both stored values and the supplied value to uppercase. The result is returned as the string true or false.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let fieldName = "fieldName_example" // String | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here.
let userInput = "userInput_example" // String | Value to validate against the allowed values associated with the requested lookup.

// Validate a value against a lookup field
ValidationsAPI.validateLookupValue(fieldName: fieldName, userInput: userInput) { (response, error) in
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
 **fieldName** | **String** | Supported validation lookup field. Only lookup datasets currently intended to provide useful values through the Validations API are exposed here. | 
 **userInput** | **String** | Value to validate against the allowed values associated with the requested lookup. | 

### Return type

[**LookupValidationResponse**](LookupValidationResponse.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

