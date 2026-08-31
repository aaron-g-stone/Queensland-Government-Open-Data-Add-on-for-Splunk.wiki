# Popular Dataset Presets

Selecting an entry in the **Popular dataset** dropdown auto-fills three fields: **Resource ID**, **Fields to ingest**, and **Sourcetype**. All presets were verified against the live `datastore_search` API (record counts below are point-in-time and will grow over time for actively-updated datasets).

Each preset's default field selection is **every field the dataset has** (including CKAN's row id, which is normalized to `ckan_id` — see [Field Naming and Normalization](Field-Naming-and-Normalization)). You can edit the selection after picking a preset.

---

## Queensland Public Hospitals

- **Resource ID:** `7de61fec-6670-4cad-a163-d955f0102cef`
- **Sourcetype:** `qldgov:opendata:hospitals`
- **Records:** ~201
- **Fields:** `_id`, `Hospital and Health Service`, `Facility Idenitifier`, `Facility Name`, `Address`, `Phone Number`, `Fax Number`

> Note: `Facility Idenitifier` is spelled that way in the source data (not a typo introduced by this add-on).

## Hospital Performance — Facilities

- **Resource ID:** `46bdf22f-498d-4918-8da6-254b04b202c1`
- **Sourcetype:** `qldgov:opendata:hospital_performance`
- **Records:** ~32
- **Fields:** `_id`, `FacilityCode`, `FacilityName`, `Address`, `ContactPhone`, `FacilityLatitude`, `FacilityLongitude`, `FacilityType`, `NumberOfTreatmentSpaces`, `OpenHours`, `OpenDays`, `FacilityDescription`, `TreatmentSpacesUpdatedDate`, `WebUrl`, `LimitedOpenHours`, `OpenTime`, `CloseTime`, `DataUploadedTimestamp`

## Active Mobile Speed Camera Sites

- **Resource ID:** `f6b5c37e-de9d-4041-8c18-f4d4b6c593a8`
- **Sourcetype:** `qldgov:opendata:speed_cameras`
- **Records:** ~3,686
- **Fields:** `_id`, `Site Number`, `Site Type`, `Site Status`, `Primary Descriptor`

## Road Crash Locations (QLD Roads)

- **Resource ID:** `e88943c0-5968-4972-a15f-38e120d72ec0`
- **Sourcetype:** `qldgov:opendata:road_crash_locations`
- **Records:** ~415,000+ (large — see the interval note in [Creating an Input](Creating-an-Input))
- **Fields:** `_id`, `Crash_Ref_Number`, `Crash_Severity`, `Crash_Year`, `Crash_Month`, `Crash_Day_Of_Week`, `Crash_Hour`, `Crash_Nature`, `Crash_Type`, `Crash_Longitude`, `Crash_Latitude`, `Crash_Street`, `Crash_Street_Intersecting`, `State_Road_Name`, `Loc_Suburb`, `Loc_Local_Government_Area`, `Loc_Post_Code`, `Loc_Police_Division`, `Loc_Police_District`, `Loc_Police_Region`, `Loc_Queensland_Transport_Region`, `Loc_Main_Roads_Region`, `Loc_ABS_Statistical_Area_2`, `Loc_ABS_Statistical_Area_3`, `Loc_ABS_Statistical_Area_4`, `Loc_ABS_Remoteness`, `Loc_State_Electorate`, `Loc_Federal_Electorate`, `Crash_Controlling_Authority`, `Crash_Roadway_Feature`, `Crash_Traffic_Control`, `Crash_Speed_Limit`, `Crash_Road_Surface_Condition`, `Crash_Atmospheric_Condition`, `Crash_Lighting_Condition`, `Crash_Road_Horiz_Align`, `Crash_Road_Vert_Align`, `Crash_DCA_Code`, `Crash_DCA_Description`, `Crash_DCA_Group_Description`, `DCA_Key_Approach_Dir`, `Count_Casualty_Fatality`, `Count_Casualty_Hospitalised`, `Count_Casualty_MedicallyTreated`, `Count_Casualty_MinorInjury`, `Count_Casualty_Total`, `Count_Unit_Car`, `Count_Unit_Motorcycle_Moped`, `Count_Unit_Truck`, `Count_Unit_Bus`, `Count_Unit_Bicycle`, `Count_Unit_Pedestrian`, `Count_Unit_Other`

## Road Crash Casualties (QLD Roads)

- **Resource ID:** `3fc53539-d529-4c1d-85f8-6c92d9e06fc8`
- **Sourcetype:** `qldgov:opendata:road_crash_casualties`
- **Records:** ~38,893
- **Fields:** `_id`, `Crash_Year`, `Crash_Police_Region`, `Casualty_Severity`, `Casualty_AgeGroup`, `Casualty_Gender`, `Casualty_RoadUserType`, `Casualty_Count`

## State & Non-State School Details

- **Resource ID:** `5b39065c-df32-415c-994c-5ff12f8de997`
- **Sourcetype:** `qldgov:opendata:schools`
- **Records:** ~1,774
- **Fields:** `_id`, `Centre Code`, `Centre Name`, `Centre Type`, `Centre Status`, `Host Centre Code`, `Host Centre Name`, `Official Low Year Level`, `Official High Year Level`, `Officer In Charge Title`, `School Band`, `Show Holiday Date`, `Internet Site`, `Phone Number`, `Restrict Contact Outside Teaching Hours`, `Fax Number`, `Actual Address Line 1`, `Actual Address Line 2`, `Actual Address Line 3`, `Actual Address Post Code`, `Postal Address Line 1`, `Postal Address Line 2`, `Postal Address Line 3`, `Postal Address Post Code`, `Education Geographic Region`, `Federal Electorate`, `State Electorate`, `Local Government Area`, `Statistical Area Level2`, `Statistical Area Level2 Code`, `Remoteness Area`, `Enrolment Effective Date`, `All Student Count`, `Campus All Student Count`, `ABN`, `Sector`, `Non-State Sector`, `Longitude`, `Latitude`

## Transport Customer Service Centres

- **Resource ID:** `81d78d4f-0cad-4145-9fe6-43526036cabf`
- **Sourcetype:** `qldgov:opendata:transport_centres`
- **Records:** ~263
- **Fields:** `_id`, `Title`, `Description`, `Keywords`, `Address 1`, `Address 2`, `Suburb`, `Postcode`, `Postal address 1`, `Postal address 2`, `Postal suburb`, `Postal postcode`, `Latitude`, `Longitude`, `Phone`, `Fax`, `Email`, `Mon am`, `Mon pm`, `Tues am`, `Tues pm`, `Wed am`, `Wed pm`, `Thurs am`, `Thurs pm`, `Fri am`, `Fri pm`, `Sat am`, `Sat pm`, `Sun am`, `Sun pm`, `Closure`, `Services`, `servicesnotoffered`, `ServiceAlert`, `AddressDetails`, `MainAlert`, `TimeAlert`, `Wheelchair`, `Type`, `Last updated`, `Initial`, `Holiday`, `URL`, `Busy`

## Cadastral Key Maps — Queensland

- **Resource ID:** `3003e2f6-517c-49e4-88f5-aa3db66f03df`
- **Sourcetype:** `qldgov:opendata:cadastral_maps`
- **Records:** ~16
- **Fields:** `_id`, `Title`, `Description`, `Publication Date`, `Map Scale`, `Map preview`, `Map preview filesize (Megabytes)`, `Download link`, `Download filesize (Megabytes)`, `Download Format`, `Additional Information`, `Copyright status`, `Map Centre Longitude`, `Map Centre Latitude`, `Conditions of Use`, `Custodian`, `contributor`, `ISO topic category`, `keywords`, `geographicDescription`, `boundingBoxEastLongitude`, `boundingBoxNorthLatitude`, `boundingBoxSouthLatitude`, `boundingBoxWestLongitude`

---

## Using a dataset that isn't in the list

Choose **"Custom / other"** and fill in the Resource ID yourself (see [Creating an Input](Creating-an-Input) for how to find one). The **Fields to ingest** picker will populate live from the API once you've entered a valid Resource ID — you don't need a preset for that to work.
