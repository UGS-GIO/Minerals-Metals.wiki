# 1. Database Name - Data locations

**Original data** from Energy Minerals is located at: M:\Shared drives\UGS_Energy Mineral\Webmap_MinResc

**Reviewed GIS data** is located at: "M:\Shared drives\UGS_Shared\Web Services\Projects\BLM Mineral Resources\Mineral_Data.gdb"

**Working map**: G:\My Drive\2021\DataMgmt\Metal_Minerals\Metal_Minerals

**Final map**: Geology Server \html\apps\blm_mineral\mxd\MineralApp.mapx"

# 2. Schema

Database schema is documented [here.](https://docs.google.com/spreadsheets/d/1R1s47KeT7apR5DjM3FVx7adDdJ2Np3ovYj2jC1V8QKI/edit#gid=1615581383)This file is a python-generated document of the field names, field types, coordinate systems, and data locations within the Final database for each feature class, table, and relationship class.

Feature classes and application-specific Fields to Search described in this [Google Sheet](https://docs.google.com/spreadsheets/d/1aYDaH9TQ3r7e_d46qhRwcOL0ljJx8xdtRN1vr7vqZfg/edit#gid=0)

Once the data is given to web services we add a prod_value_symbol integer field. This field has values of 0,1,2, and 3. The values correspond to the Production field and are only used for symbology (symbol size varies by Production). 0-None (and undefined/unspecified values), 1-Small, 2-Medium, 3-Large

Relationship classes: None

Domains: None

Subtypes: None


# 3. Permissions

The feature service is an editable layer, while the app's feature service view is not editable. The feature service can only be edited by the data manager right now, but can be shared to other members of the application if needed. 


# 4. Workflow

The Energy and Minerals group provides raw data. The raw data is reviewed by the GIS Manager and projected into the WGS 84 aux sphere. Once the GIS Manager reviews the data, the data is added to the working map and symbolized. The data manager checks to see if the PDF attachments are with the Mining Districts and the WSA BLM Land Assessment layer. The attribute table is modified to sentence case when the App is going to show that field. Once the working map is finished, all data is moved over to the Geology Server final map. The data from this map is published as a feature service on AGOL. 

# 5. Update schedule

Once a year

# 6. Data services

https://github.com/UGS-GIO/Minerals-Metals/wiki/Data-Service-locations
