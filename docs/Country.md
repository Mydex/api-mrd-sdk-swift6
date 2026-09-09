# Country

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | [**CountryName**](CountryName.md) |  | 
**cca2** | **String** |  | 
**cca3** | **String** |  | 
**ccn3** | **String** |  | 
**independent** | **Int** | Whether the country is independent. The current database response serializes this as 0 or 1. | 
**status** | **String** |  | 
**unMember** | **Int** | Whether the country is a United Nations member. The current database response serializes this as 0 or 1. | 
**capital** | **[String]** |  | 
**altSpellings** | **[String]** |  | 
**region** | **String** |  | 
**subregion** | **String** |  | 
**languages** | **[String: String]** | Language codes mapped to language names. | 
**landlocked** | **Int** | Whether the country is landlocked. The current database response serializes this as 0 or 1. | 
**area** | **Double** |  | 
**demonyms** | [String: CountryDemonym] |  | 
**translations** | [String: CountryTranslation] |  | 
**flag** | **String** |  | 
**maps** | [**CountryMaps**](CountryMaps.md) |  | 
**population** | **Int64** |  | 
**gini** | **[String: Double]** | Gini coefficient values keyed by year. Countries without Gini data return an empty object. | 
**fifa** | **String** | FIFA country code. The source may also return an empty string. | 
**car** | [**CountryCar**](CountryCar.md) |  | 
**timezones** | **[String]** |  | 
**continents** | **[String]** |  | 
**flags** | [**CountryFlags**](CountryFlags.md) |  | 
**coatOfArms** | [**CountryCoatOfArms**](CountryCoatOfArms.md) |  | 
**startOfWeek** | **String** |  | 
**capitalInfo** | [**CountryCapitalInfo**](CountryCapitalInfo.md) |  | 
**postalCode** | [**CountryPostalCode**](CountryPostalCode.md) |  | 
**currencies** | [String: CountryCurrency] |  | 
**idd** | [**CountryIdd**](CountryIdd.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


