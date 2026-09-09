# MeasurementsAPI

All URIs are relative to *https://api-mrd.mydex.org*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getActivityType**](MeasurementsAPI.md#getactivitytype) | **GET** /measurements/activity-type/{id} | Retrieve an activity type by ID
[**getActivityTypes**](MeasurementsAPI.md#getactivitytypes) | **GET** /measurements/activity-type | Retrieve all activity types
[**getBloodPressureMeasurement**](MeasurementsAPI.md#getbloodpressuremeasurement) | **GET** /measurements/blood-pressure-measurement/{id} | Retrieve a blood pressure measurement type by ID
[**getBloodPressureMeasurements**](MeasurementsAPI.md#getbloodpressuremeasurements) | **GET** /measurements/blood-pressure-measurement | Retrieve all blood pressure measurement types
[**getBloodSpecimenSource**](MeasurementsAPI.md#getbloodspecimensource) | **GET** /measurements/blood-specimen-source/{id} | Retrieve a blood specimen source by ID
[**getBloodSpecimenSources**](MeasurementsAPI.md#getbloodspecimensources) | **GET** /measurements/blood-specimen-source | Retrieve all blood specimen sources
[**getBodyPosition**](MeasurementsAPI.md#getbodyposition) | **GET** /measurements/body-position/{id} | Retrieve a body position by ID
[**getBodyPositions**](MeasurementsAPI.md#getbodypositions) | **GET** /measurements/body-position | Retrieve all body positions
[**getBodyTemperatureLocation**](MeasurementsAPI.md#getbodytemperaturelocation) | **GET** /measurements/body-temperature-location/{id} | Retrieve a body temperature location by ID
[**getBodyTemperatureLocations**](MeasurementsAPI.md#getbodytemperaturelocations) | **GET** /measurements/body-temperature-location | Retrieve all body temperature locations
[**getCervicalDilation**](MeasurementsAPI.md#getcervicaldilation) | **GET** /measurements/cervical-dilation/{id} | Retrieve a cervical dilation by ID
[**getCervicalDilations**](MeasurementsAPI.md#getcervicaldilations) | **GET** /measurements/cervical-dilation | Retrieve all cervical dilations
[**getCervicalFirmness**](MeasurementsAPI.md#getcervicalfirmness) | **GET** /measurements/cervical-firmness/{id} | Retrieve a cervical firmness value by ID
[**getCervicalFirmnessValues**](MeasurementsAPI.md#getcervicalfirmnessvalues) | **GET** /measurements/cervical-firmness | Retrieve all cervical firmness values
[**getCervicalMucusAmount**](MeasurementsAPI.md#getcervicalmucusamount) | **GET** /measurements/cervical-mucus-amount/{id} | Retrieve a cervical mucus amount by ID
[**getCervicalMucusAmounts**](MeasurementsAPI.md#getcervicalmucusamounts) | **GET** /measurements/cervical-mucus-amount | Retrieve all cervical mucus amounts
[**getCervicalMucusTexture**](MeasurementsAPI.md#getcervicalmucustexture) | **GET** /measurements/cervical-mucus-texture/{id} | Retrieve a cervical mucus texture by ID
[**getCervicalMucusTextures**](MeasurementsAPI.md#getcervicalmucustextures) | **GET** /measurements/cervical-mucus-texture | Retrieve all cervical mucus textures
[**getCervicalPosition**](MeasurementsAPI.md#getcervicalposition) | **GET** /measurements/cervical-position/{id} | Retrieve a cervical position by ID
[**getCervicalPositions**](MeasurementsAPI.md#getcervicalpositions) | **GET** /measurements/cervical-position | Retrieve all cervical positions
[**getExerciseTypeByName**](MeasurementsAPI.md#getexercisetypebyname) | **GET** /measurements/exercise-type/{exercise_type_name} | Retrieve an exercise type by name
[**getExerciseTypes**](MeasurementsAPI.md#getexercisetypes) | **GET** /measurements/exercise-type | Retrieve all exercise types
[**getMealType**](MeasurementsAPI.md#getmealtype) | **GET** /measurements/meal-type/{id} | Retrieve a meal type by ID
[**getMealTypes**](MeasurementsAPI.md#getmealtypes) | **GET** /measurements/meal-type | Retrieve all meal types
[**getMeasurementGroup**](MeasurementsAPI.md#getmeasurementgroup) | **GET** /measurements/groups/{id} | Retrieve a measurement group by ID
[**getMeasurementGroups**](MeasurementsAPI.md#getmeasurementgroups) | **GET** /measurements/groups | Retrieve all measurement groups
[**getMeasurementType**](MeasurementsAPI.md#getmeasurementtype) | **GET** /measurements/types/{id} | Retrieve a measurement type by ID
[**getMeasurementTypes**](MeasurementsAPI.md#getmeasurementtypes) | **GET** /measurements/types | Retrieve all measurement types
[**getMeasurementUnit**](MeasurementsAPI.md#getmeasurementunit) | **GET** /measurements/units/{id} | Retrieve a unit of measure by ID
[**getMeasurementUnits**](MeasurementsAPI.md#getmeasurementunits) | **GET** /measurements/units | Retrieve all units of measure
[**getResistanceType**](MeasurementsAPI.md#getresistancetype) | **GET** /measurements/resistance-type/{id} | Retrieve a resistance type by ID
[**getResistanceTypes**](MeasurementsAPI.md#getresistancetypes) | **GET** /measurements/resistance-type | Retrieve all resistance types
[**getSleepSegmentType**](MeasurementsAPI.md#getsleepsegmenttype) | **GET** /measurements/sleep-segment-type/{id} | Retrieve a sleep segment type by ID
[**getSleepSegmentTypes**](MeasurementsAPI.md#getsleepsegmenttypes) | **GET** /measurements/sleep-segment-type | Retrieve all sleep segment types
[**getTemporalRelationToMeal**](MeasurementsAPI.md#gettemporalrelationtomeal) | **GET** /measurements/temporal-relation-to-meal/{id} | Retrieve a temporal relation to meals by ID
[**getTemporalRelationToSleep**](MeasurementsAPI.md#gettemporalrelationtosleep) | **GET** /measurements/temporal-relation-to-sleep/{id} | Retrieve a temporal relation to sleep by ID
[**getTemporalRelationsToMeal**](MeasurementsAPI.md#gettemporalrelationstomeal) | **GET** /measurements/temporal-relation-to-meal | Retrieve all temporal relations to meals
[**getTemporalRelationsToSleep**](MeasurementsAPI.md#gettemporalrelationstosleep) | **GET** /measurements/temporal-relation-to-sleep | Retrieve all temporal relations to sleep


# **getActivityType**
```swift
    open class func getActivityType(xMrdScopes: XMrdScopes_getActivityType, id: Int, completion: @escaping (_ data: MeasurementActivityTypeResult?, _ error: Error?) -> Void)
```

Retrieve an activity type by ID

Returns the activity type matching the supplied activity_type_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve an activity type by ID
MeasurementsAPI.getActivityType(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementActivityTypeResult**](MeasurementActivityTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getActivityTypes**
```swift
    open class func getActivityTypes(xMrdScopes: XMrdScopes_getActivityTypes, completion: @escaping (_ data: MeasurementActivityTypesResult?, _ error: Error?) -> Void)
```

Retrieve all activity types

Returns activity types including the database record ID, activity type ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all activity types
MeasurementsAPI.getActivityTypes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementActivityTypesResult**](MeasurementActivityTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBloodPressureMeasurement**
```swift
    open class func getBloodPressureMeasurement(xMrdScopes: XMrdScopes_getBloodPressureMeasurement, id: Int, completion: @escaping (_ data: MeasurementBloodPressureMeasurementResult?, _ error: Error?) -> Void)
```

Retrieve a blood pressure measurement type by ID

Returns the blood pressure measurement type matching the supplied blood_pressure_measurement_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a blood pressure measurement type by ID
MeasurementsAPI.getBloodPressureMeasurement(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementBloodPressureMeasurementResult**](MeasurementBloodPressureMeasurementResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBloodPressureMeasurements**
```swift
    open class func getBloodPressureMeasurements(xMrdScopes: XMrdScopes_getBloodPressureMeasurements, completion: @escaping (_ data: MeasurementBloodPressureMeasurementsResult?, _ error: Error?) -> Void)
```

Retrieve all blood pressure measurement types

Returns blood pressure measurement types including the database record ID, blood pressure measurement ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all blood pressure measurement types
MeasurementsAPI.getBloodPressureMeasurements(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementBloodPressureMeasurementsResult**](MeasurementBloodPressureMeasurementsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBloodSpecimenSource**
```swift
    open class func getBloodSpecimenSource(xMrdScopes: XMrdScopes_getBloodSpecimenSource, id: Int, completion: @escaping (_ data: MeasurementBloodSpecimenSourceResult?, _ error: Error?) -> Void)
```

Retrieve a blood specimen source by ID

Returns the blood specimen source matching the supplied blood_specimen_source_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a blood specimen source by ID
MeasurementsAPI.getBloodSpecimenSource(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementBloodSpecimenSourceResult**](MeasurementBloodSpecimenSourceResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBloodSpecimenSources**
```swift
    open class func getBloodSpecimenSources(xMrdScopes: XMrdScopes_getBloodSpecimenSources, completion: @escaping (_ data: MeasurementBloodSpecimenSourcesResult?, _ error: Error?) -> Void)
```

Retrieve all blood specimen sources

Returns blood specimen sources including the database record ID, blood specimen source ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all blood specimen sources
MeasurementsAPI.getBloodSpecimenSources(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementBloodSpecimenSourcesResult**](MeasurementBloodSpecimenSourcesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBodyPosition**
```swift
    open class func getBodyPosition(xMrdScopes: XMrdScopes_getBodyPosition, id: Int, completion: @escaping (_ data: MeasurementBodyPositionResult?, _ error: Error?) -> Void)
```

Retrieve a body position by ID

Returns the body position matching the supplied body_position_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a body position by ID
MeasurementsAPI.getBodyPosition(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementBodyPositionResult**](MeasurementBodyPositionResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBodyPositions**
```swift
    open class func getBodyPositions(xMrdScopes: XMrdScopes_getBodyPositions, completion: @escaping (_ data: MeasurementBodyPositionsResult?, _ error: Error?) -> Void)
```

Retrieve all body positions

Returns body positions including the database record ID, body position ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all body positions
MeasurementsAPI.getBodyPositions(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementBodyPositionsResult**](MeasurementBodyPositionsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBodyTemperatureLocation**
```swift
    open class func getBodyTemperatureLocation(xMrdScopes: XMrdScopes_getBodyTemperatureLocation, id: Int, completion: @escaping (_ data: MeasurementBodyTemperatureLocationResult?, _ error: Error?) -> Void)
```

Retrieve a body temperature location by ID

Returns the body temperature location matching the supplied body_temperature_location_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a body temperature location by ID
MeasurementsAPI.getBodyTemperatureLocation(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementBodyTemperatureLocationResult**](MeasurementBodyTemperatureLocationResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBodyTemperatureLocations**
```swift
    open class func getBodyTemperatureLocations(xMrdScopes: XMrdScopes_getBodyTemperatureLocations, completion: @escaping (_ data: MeasurementBodyTemperatureLocationsResult?, _ error: Error?) -> Void)
```

Retrieve all body temperature locations

Returns body temperature locations including the database record ID, body temperature location ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all body temperature locations
MeasurementsAPI.getBodyTemperatureLocations(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementBodyTemperatureLocationsResult**](MeasurementBodyTemperatureLocationsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalDilation**
```swift
    open class func getCervicalDilation(xMrdScopes: XMrdScopes_getCervicalDilation, id: Int, completion: @escaping (_ data: MeasurementCervicalDilationResult?, _ error: Error?) -> Void)
```

Retrieve a cervical dilation by ID

Returns the cervical dilation matching the supplied cervical_dilation_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a cervical dilation by ID
MeasurementsAPI.getCervicalDilation(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementCervicalDilationResult**](MeasurementCervicalDilationResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalDilations**
```swift
    open class func getCervicalDilations(xMrdScopes: XMrdScopes_getCervicalDilations, completion: @escaping (_ data: MeasurementCervicalDilationsResult?, _ error: Error?) -> Void)
```

Retrieve all cervical dilations

Returns cervical dilations including the database record ID, cervical dilation ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all cervical dilations
MeasurementsAPI.getCervicalDilations(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementCervicalDilationsResult**](MeasurementCervicalDilationsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalFirmness**
```swift
    open class func getCervicalFirmness(xMrdScopes: XMrdScopes_getCervicalFirmness, id: Int, completion: @escaping (_ data: MeasurementCervicalFirmnessResult?, _ error: Error?) -> Void)
```

Retrieve a cervical firmness value by ID

Returns the cervical firmness value matching the supplied cervical_firmness_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a cervical firmness value by ID
MeasurementsAPI.getCervicalFirmness(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementCervicalFirmnessResult**](MeasurementCervicalFirmnessResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalFirmnessValues**
```swift
    open class func getCervicalFirmnessValues(xMrdScopes: XMrdScopes_getCervicalFirmnessValues, completion: @escaping (_ data: MeasurementCervicalFirmnessValuesResult?, _ error: Error?) -> Void)
```

Retrieve all cervical firmness values

Returns cervical firmness values including the database record ID, cervical firmness ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all cervical firmness values
MeasurementsAPI.getCervicalFirmnessValues(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementCervicalFirmnessValuesResult**](MeasurementCervicalFirmnessValuesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalMucusAmount**
```swift
    open class func getCervicalMucusAmount(xMrdScopes: XMrdScopes_getCervicalMucusAmount, id: Int, completion: @escaping (_ data: MeasurementCervicalMucusAmountResult?, _ error: Error?) -> Void)
```

Retrieve a cervical mucus amount by ID

Returns the cervical mucus amount matching the supplied cervical_mucus_amount_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a cervical mucus amount by ID
MeasurementsAPI.getCervicalMucusAmount(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementCervicalMucusAmountResult**](MeasurementCervicalMucusAmountResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalMucusAmounts**
```swift
    open class func getCervicalMucusAmounts(xMrdScopes: XMrdScopes_getCervicalMucusAmounts, completion: @escaping (_ data: MeasurementCervicalMucusAmountsResult?, _ error: Error?) -> Void)
```

Retrieve all cervical mucus amounts

Returns cervical mucus amounts including the database record ID, cervical mucus amount ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all cervical mucus amounts
MeasurementsAPI.getCervicalMucusAmounts(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementCervicalMucusAmountsResult**](MeasurementCervicalMucusAmountsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalMucusTexture**
```swift
    open class func getCervicalMucusTexture(xMrdScopes: XMrdScopes_getCervicalMucusTexture, id: Int, completion: @escaping (_ data: MeasurementCervicalMucusTextureResult?, _ error: Error?) -> Void)
```

Retrieve a cervical mucus texture by ID

Returns the cervical mucus texture matching the supplied cervical_mucus_texture_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a cervical mucus texture by ID
MeasurementsAPI.getCervicalMucusTexture(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementCervicalMucusTextureResult**](MeasurementCervicalMucusTextureResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalMucusTextures**
```swift
    open class func getCervicalMucusTextures(xMrdScopes: XMrdScopes_getCervicalMucusTextures, completion: @escaping (_ data: MeasurementCervicalMucusTexturesResult?, _ error: Error?) -> Void)
```

Retrieve all cervical mucus textures

Returns cervical mucus textures including the database record ID, cervical mucus texture ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all cervical mucus textures
MeasurementsAPI.getCervicalMucusTextures(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementCervicalMucusTexturesResult**](MeasurementCervicalMucusTexturesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalPosition**
```swift
    open class func getCervicalPosition(xMrdScopes: XMrdScopes_getCervicalPosition, id: Int, completion: @escaping (_ data: MeasurementCervicalPositionResult?, _ error: Error?) -> Void)
```

Retrieve a cervical position by ID

Returns the cervical position matching the supplied cervical_position_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a cervical position by ID
MeasurementsAPI.getCervicalPosition(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementCervicalPositionResult**](MeasurementCervicalPositionResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCervicalPositions**
```swift
    open class func getCervicalPositions(xMrdScopes: XMrdScopes_getCervicalPositions, completion: @escaping (_ data: MeasurementCervicalPositionsResult?, _ error: Error?) -> Void)
```

Retrieve all cervical positions

Returns cervical positions including the database record ID, cervical position ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all cervical positions
MeasurementsAPI.getCervicalPositions(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementCervicalPositionsResult**](MeasurementCervicalPositionsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getExerciseTypeByName**
```swift
    open class func getExerciseTypeByName(xMrdScopes: XMrdScopes_getExerciseTypeByName, exerciseTypeName: String, completion: @escaping (_ data: MeasurementExerciseTypeResult?, _ error: Error?) -> Void)
```

Retrieve an exercise type by name

Returns the exercise type matching the supplied exercise_type_name.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let exerciseTypeName = "exerciseTypeName_example" // String | Exercise type name used to retrieve a specific exercise-type record.

// Retrieve an exercise type by name
MeasurementsAPI.getExerciseTypeByName(xMrdScopes: xMrdScopes, exerciseTypeName: exerciseTypeName) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **exerciseTypeName** | **String** | Exercise type name used to retrieve a specific exercise-type record. | 

### Return type

[**MeasurementExerciseTypeResult**](MeasurementExerciseTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getExerciseTypes**
```swift
    open class func getExerciseTypes(xMrdScopes: XMrdScopes_getExerciseTypes, completion: @escaping (_ data: MeasurementExerciseTypesResult?, _ error: Error?) -> Void)
```

Retrieve all exercise types

Returns exercise types including the database record ID, exercise type name and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all exercise types
MeasurementsAPI.getExerciseTypes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementExerciseTypesResult**](MeasurementExerciseTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMealType**
```swift
    open class func getMealType(xMrdScopes: XMrdScopes_getMealType, id: Int, completion: @escaping (_ data: MeasurementMealTypeResult?, _ error: Error?) -> Void)
```

Retrieve a meal type by ID

Returns the meal type matching the supplied meal_type_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a meal type by ID
MeasurementsAPI.getMealType(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementMealTypeResult**](MeasurementMealTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMealTypes**
```swift
    open class func getMealTypes(xMrdScopes: XMrdScopes_getMealTypes, completion: @escaping (_ data: MeasurementMealTypesResult?, _ error: Error?) -> Void)
```

Retrieve all meal types

Returns meal types including the database record ID, meal type ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all meal types
MeasurementsAPI.getMealTypes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementMealTypesResult**](MeasurementMealTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMeasurementGroup**
```swift
    open class func getMeasurementGroup(xMrdScopes: XMrdScopes_getMeasurementGroup, id: Int, completion: @escaping (_ data: MeasurementGroupResult?, _ error: Error?) -> Void)
```

Retrieve a measurement group by ID

Returns the measurement group matching the supplied database record ID.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a measurement group by ID
MeasurementsAPI.getMeasurementGroup(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementGroupResult**](MeasurementGroupResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMeasurementGroups**
```swift
    open class func getMeasurementGroups(xMrdScopes: XMrdScopes_getMeasurementGroups, completion: @escaping (_ data: MeasurementGroupsResult?, _ error: Error?) -> Void)
```

Retrieve all measurement groups

Returns the available measurement groups and their definitions.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all measurement groups
MeasurementsAPI.getMeasurementGroups(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementGroupsResult**](MeasurementGroupsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMeasurementType**
```swift
    open class func getMeasurementType(xMrdScopes: XMrdScopes_getMeasurementType, id: Int, completion: @escaping (_ data: MeasurementTypeResult?, _ error: Error?) -> Void)
```

Retrieve a measurement type by ID

Returns the measurement definition matching the supplied measurement ID.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a measurement type by ID
MeasurementsAPI.getMeasurementType(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementTypeResult**](MeasurementTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMeasurementTypes**
```swift
    open class func getMeasurementTypes(xMrdScopes: XMrdScopes_getMeasurementTypes, completion: @escaping (_ data: MeasurementTypesResult?, _ error: Error?) -> Void)
```

Retrieve all measurement types

Returns measurement definitions including the measurement name, group and unit.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all measurement types
MeasurementsAPI.getMeasurementTypes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementTypesResult**](MeasurementTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMeasurementUnit**
```swift
    open class func getMeasurementUnit(xMrdScopes: XMrdScopes_getMeasurementUnit, id: Int, completion: @escaping (_ data: MeasurementUnitResult?, _ error: Error?) -> Void)
```

Retrieve a unit of measure by ID

Returns the unit of measure matching the supplied database record ID.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a unit of measure by ID
MeasurementsAPI.getMeasurementUnit(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementUnitResult**](MeasurementUnitResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMeasurementUnits**
```swift
    open class func getMeasurementUnits(xMrdScopes: XMrdScopes_getMeasurementUnits, completion: @escaping (_ data: MeasurementUnitsResult?, _ error: Error?) -> Void)
```

Retrieve all units of measure

Returns available measurement units and their definitions.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all units of measure
MeasurementsAPI.getMeasurementUnits(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementUnitsResult**](MeasurementUnitsResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getResistanceType**
```swift
    open class func getResistanceType(xMrdScopes: XMrdScopes_getResistanceType, id: Int, completion: @escaping (_ data: MeasurementResistanceTypeResult?, _ error: Error?) -> Void)
```

Retrieve a resistance type by ID

Returns the resistance type matching the supplied resistance_type_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a resistance type by ID
MeasurementsAPI.getResistanceType(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementResistanceTypeResult**](MeasurementResistanceTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getResistanceTypes**
```swift
    open class func getResistanceTypes(xMrdScopes: XMrdScopes_getResistanceTypes, completion: @escaping (_ data: MeasurementResistanceTypesResult?, _ error: Error?) -> Void)
```

Retrieve all resistance types

Returns resistance types including the database record ID, resistance type ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all resistance types
MeasurementsAPI.getResistanceTypes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementResistanceTypesResult**](MeasurementResistanceTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getSleepSegmentType**
```swift
    open class func getSleepSegmentType(xMrdScopes: XMrdScopes_getSleepSegmentType, id: Int, completion: @escaping (_ data: MeasurementSleepSegmentTypeResult?, _ error: Error?) -> Void)
```

Retrieve a sleep segment type by ID

Returns the sleep segment type matching the supplied sleep_segment_type_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a sleep segment type by ID
MeasurementsAPI.getSleepSegmentType(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementSleepSegmentTypeResult**](MeasurementSleepSegmentTypeResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getSleepSegmentTypes**
```swift
    open class func getSleepSegmentTypes(xMrdScopes: XMrdScopes_getSleepSegmentTypes, completion: @escaping (_ data: MeasurementSleepSegmentTypesResult?, _ error: Error?) -> Void)
```

Retrieve all sleep segment types

Returns sleep segment types including the database record ID, sleep segment type ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all sleep segment types
MeasurementsAPI.getSleepSegmentTypes(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementSleepSegmentTypesResult**](MeasurementSleepSegmentTypesResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getTemporalRelationToMeal**
```swift
    open class func getTemporalRelationToMeal(xMrdScopes: XMrdScopes_getTemporalRelationToMeal, id: Int, completion: @escaping (_ data: MeasurementTemporalRelationToMealResult?, _ error: Error?) -> Void)
```

Retrieve a temporal relation to meals by ID

Returns the temporal relation to meal matching the supplied temporal_relation_to_meal_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a temporal relation to meals by ID
MeasurementsAPI.getTemporalRelationToMeal(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementTemporalRelationToMealResult**](MeasurementTemporalRelationToMealResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getTemporalRelationToSleep**
```swift
    open class func getTemporalRelationToSleep(xMrdScopes: XMrdScopes_getTemporalRelationToSleep, id: Int, completion: @escaping (_ data: MeasurementTemporalRelationToSleepResult?, _ error: Error?) -> Void)
```

Retrieve a temporal relation to sleep by ID

Returns the temporal relation to sleep matching the supplied temporal_relation_to_sleep_id.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)
let id = 987 // Int | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings.

// Retrieve a temporal relation to sleep by ID
MeasurementsAPI.getTemporalRelationToSleep(xMrdScopes: xMrdScopes, id: id) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]
 **id** | **Int** | Numeric lookup identifier used by the requested Measurements endpoint. The response may serialize identifiers as strings. | 

### Return type

[**MeasurementTemporalRelationToSleepResult**](MeasurementTemporalRelationToSleepResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getTemporalRelationsToMeal**
```swift
    open class func getTemporalRelationsToMeal(xMrdScopes: XMrdScopes_getTemporalRelationsToMeal, completion: @escaping (_ data: MeasurementTemporalRelationsToMealResult?, _ error: Error?) -> Void)
```

Retrieve all temporal relations to meals

Returns temporal relations to meals including the database record ID, relation ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all temporal relations to meals
MeasurementsAPI.getTemporalRelationsToMeal(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementTemporalRelationsToMealResult**](MeasurementTemporalRelationsToMealResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getTemporalRelationsToSleep**
```swift
    open class func getTemporalRelationsToSleep(xMrdScopes: XMrdScopes_getTemporalRelationsToSleep, completion: @escaping (_ data: MeasurementTemporalRelationsToSleepResult?, _ error: Error?) -> Void)
```

Retrieve all temporal relations to sleep

Returns temporal relations to sleep including the database record ID, relation ID and description.

### Example
```swift
// The following code samples are still beta. For any issue, please report via http://github.com/OpenAPITools/openapi-generator/issues/new
import OpenAPIClient

let xMrdScopes = "xMrdScopes_example" // String | MRD service scope required for Measurements endpoints. (default to .measurements)

// Retrieve all temporal relations to sleep
MeasurementsAPI.getTemporalRelationsToSleep(xMrdScopes: xMrdScopes) { (response, error) in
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
 **xMrdScopes** | **String** | MRD service scope required for Measurements endpoints. | [default to .measurements]

### Return type

[**MeasurementTemporalRelationsToSleepResult**](MeasurementTemporalRelationsToSleepResult.md)

### Authorization

[oauth2](../README.md#oauth2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

