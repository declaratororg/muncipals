# muncipals

Data on personalities that have worked in the municipal system in Russia, their assets and income. Almost all data sources from asset and income declarations, published by Russian structures under the anticorruption legislation. Data have been collected and treated by  declarator.org and extracted from its database the November 1st, 2025. 

For any inqueries please contact mail@declarator.org

## general files description

municipal_heads.csv - list of records where the "position" field refer to a head of municipality
municipal_heads_other_positions.csv - list of records on positions, that have been occupied by the same persons that in municipal_heads in other (not municipal) structures 
cities_and_distric_heads_income.csv - incomes of persons and close family that occupied the positions of head of municipalities in cities (городской округ) or municipal districts (Муниципальный район)
cities_and_distric_heads_realestate.csv - realestate of persons and close family that occupied the positions of head of municipalities in cities (городской округ) or municipal districts (Муниципальный район)
cities_and_districts_heads_vehicles.csv - vehicles of persons and close family that occupied the positions of head of municipalities in cities (городской округ) or municipal districts (Муниципальный район)

## codebook for files

### municipal_heads.csv and municipal_heads_other_positions.csv

#### position
the position of the person, as cited in declarator.org DB

#### person_fio
full person name, as stored in declarator.org or as writen in source document

#### person_id
id of the person in declarator.org. This can be blank in municipal_heads.csv if the record is not linked to a person in declarator.org and can not in municipal_heads_other_positions.csv cause this identificator is used to extract the data.

#### name
name of the office (municipality)

#### office_id
id of the office (municipality) in declarator

#### region_name
the name of the subject of the Russian Federation where the municipality is located

#### publish_year
year of original data disclosure, i.e. the 15 of April of this year the cited person occupied the mentioned position

### cities_and_distric_heads_income.csv

#### section_id
id of the record in declarator.org

#### person_id 
id of the person in declarator.org

#### person_name
full person name, as stored in declarator.org or as writen in source document

#### owner
who is the person that have the income (declarant, family member)

#### person_link
the link to the record at declarator.org website

#### office_name
name of the office (municipality)

#### region
the name of the subject of the Russian Federation where the municipality is located

#### position
the position of the person, as cited in declarator.org DB

#### reported_year
The year when the income was received, the income have been received from January 1st to December 31 of this year

#### income_size
Income in Russian roubles, as declared in anticorruption declaration. The legislation require ot include different income sources in the aggregated number: salary, pension, heritage and other 

### cities_and_distric_heads_realestate.csv

#### section_id
id of the record in declarator.org

#### person_id 
id of the person in declarator.org

#### person_name
full person name, as stored in declarator.org or as writen in source document

#### owner
who is the person that own the realestate (declarant, family member)

#### person_link
the link to the record at declarator.org website

#### office_name
name of the office (municipality)

#### region
the name of the subject of the Russian Federation where the municipality is located

#### position
the position of the person, as cited in declarator.org DB

#### reported_year
The reporting year, realestate ownership is declared as is on December 31 of this year 

#### realestate_type
Type of realestate: appartment, house, summer house, land plot, other

#### realestate_size
the size of the real estate in square meters

#### ownership_type
Type of ownership: individual, joint, shared

#### share_size
The size of the share in case if shared ownership and share disclosed

### cities_and_districts_heads_vehicles.csv

#### section_id
id of the record in declarator.org

#### person_id 
id of the person in declarator.org

#### person_name
full person name, as stored in declarator.org or as writen in source document

#### owner
who is the person that own the vehicle (declarant, family member)

#### person_link
the link to the record at declarator.org website

#### office_name
name of the office (municipality)

#### region
the name of the subject of the Russian Federation where the municipality is located

#### position
the position of the person, as cited in declarator.org DB

#### reported_year
The reporting year, vehicle ownership is declared as is on December 31 of this year 

#### vehicle_type
type of vehicle: private car, truck ...

#### manufactureyear
year of manufacturing of the vehicle, omited in most case cause not present in the original files

#### brand_name
brand name as recognized and normalised while recognition the files 

#### model_name
model name as recognized and normalised while recognition the files 

#### brand_id
id of the brand/model in declarator.org 