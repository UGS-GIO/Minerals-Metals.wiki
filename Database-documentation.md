# 1. Database Name - Data locations

**Original data** from Energy Minerals is located at: M:\Shared drives\UGS_Energy Mineral\Webmap_MinResc or M:\Shared drives\UGS_Shared\Rupke
-Before adding new data to the web app, download the latest version of the data from AGOL and use that as your 'base' data

**Working map**: G:\My Drive\Projects\Metal_Minerals\workingmap

**Final map**: "\\168.180.168.181\geology\html\apps\blm_mineral\mxd\Metal_Minerals\Metal_Minerals.aprx""

# 2. Schema

Database schema is documented [here.](https://docs.google.com/spreadsheets/d/1R1s47KeT7apR5DjM3FVx7adDdJ2Np3ovYj2jC1V8QKI/edit#gid=1615581383)This file is a python-generated document of the field names, field types, coordinate systems, and data locations within the Final database for each feature class, table, and relationship class.

Popup Information for the web feature classes and application-specific Fields to Search described in this [Google Sheet] (https://docs.google.com/spreadsheets/d/1aYDaH9TQ3r7e_d46qhRwcOL0ljJx8xdtRN1vr7vqZfg/edit#gid=0)

UMOS layer: I changed the following fields to Title case (they were all uppercase): Site_Name, Type, Production, Dep_Size, Ore_Minerals, Mining District, County. I also converted abbreviations to full words for the webpopups (i.e. Type Ind. Min. was converted to Industrial Mineral). "UNIDENTIFIED" values in the Commodity field were changed to Title case. 
Once the data is given to web services we added two fields. The first one added was Prod_Value_symbol, an integer field that mimics the Production field.
The second field added - Type_Value_symbol, is an integer field that mimics the Type field. Where symbol label is not specified for Type_Value_symbol, we used the Type field value. See linked google doc for information about these two fields.

https://docs.google.com/spreadsheets/d/1mJIx_yclLwMlTqrzM53cfnFXS2OCZylKVCjAWy5VvC0/edit?usp=sharing


Industrial Mineral Layers: Add field named "Commodity" with the commodity name in the field (i.e. Silica)

Attachments - the Mining Districts each have an attached PDF

Relationship classes: Mining Districts related to miningdistrict_photos : primary key: District to foreign key: mining_district - One to many, relationship ID 0 (the 0 indicates the order the relationships were built in the geodatabase. The next relationship built would have an ID of 1. Each time a relationship is rebuilt in the geodatabase, they MUST be built in the same exact order)

Related data: the BLM WSA Mineral Land Assessment layer has a URL field that redirects to PDFs

Domains: None

Subtypes: None

REST endpoint schema: https://lucid.app/lucidchart/38d2a2ec-ea52-4fa6-a73f-50033486a589/edit?viewport_loc=-734%2C-525%2C2763%2C1388%2C0_0&invitationId=inv_76115a74-e4b3-4377-b220-38c0e35accaf




# 3. Permissions

The feature service is an editable layer, while the app's feature service view is not editable. The feature service can only be edited by the data manager right now, but can be shared to other members of the application if needed. 


# 4. Workflow

The Energy and Minerals group provides raw data. The raw data is reviewed by the GIS Manager and projected into the WGS 84 aux sphere. Once the GIS Manager reviews the data, the data is added to the working map and symbolized. The data manager checks to see if the PDF attachments are with the Mining Districts and the WSA BLM Land Assessment layer. The attribute table is modified to sentence case when the App is going to show that field. Once the working map is finished, all data is moved over to the Geology Server final map. The data from this map is published as a feature service on AGOL. 

# 5. Update schedule

Once a year

# 6. Data services

https://github.com/UGS-GIO/Minerals-Metals/wiki/Data-Service-locations
