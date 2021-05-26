# 1. Database Name - Data locations

**Original data** from Energy Minerals is located at: M:\Shared drives\UGS_Energy Mineral\Webmap_MinResc

**Reviewed GIS data** is located at: "M:\Shared drives\UGS_Shared\Web Services\Projects\BLM Mineral Resources\Mineral_Data.gdb"

**Working map**: G:\My Drive\2021\DataMgmt\Metal_Minerals\Metal_Minerals

**Final map**: Geology Server \html\apps\blm_mineral\mxd\MineralApp.mapx"

# 2. Schema

Database schema is documented [here.](https://docs.google.com/spreadsheets/d/1R1s47KeT7apR5DjM3FVx7adDdJ2Np3ovYj2jC1V8QKI/edit#gid=1615581383)This file is a python-generated document of the field names, field types, coordinate systems, and data locations within the Final database for each feature class, table, and relationship class.

Feature classes and application-specific Fields to Search described in this [Google Sheet](https://docs.google.com/spreadsheets/d/1aYDaH9TQ3r7e_d46qhRwcOL0ljJx8xdtRN1vr7vqZfg/edit#gid=0)

I changed the following fields to Title case (they were all uppercase): Type, Production, Dep_Size, Mining District, County. I also converted abbreviations to full words for the webpopups (i.e. Type Ind. Min. was converted to Industrial Mineral). 

Once the data is given to web services we added two fields. The first one is Prod_Value_symbol, an integer field that mimics the Production field. 

Prod_Value_symbol           Production field value
0                       None, UND (undefined) or Null
1                             Small
2                             Medium
3                             Large


The second field added - Type_Value_symbol, an integer field that mimics the Type field. Where symbol label is not specified, we used the Type field value.

Type_Value_Symbol               Type field Value                  Symbol label                  RGB value
0                                None or Null                      Unspecified                   78,78,78
1                                Energy                                                          255, 211, 127
2                                Industrial Mineral                                              225, 225, 225
3                                Industrial Mineral - Energy                                     214, 157, 188
4                                Metal                                                           158, 215, 194
5                                Metal - Energy                                                  158, 170, 215
6                                Metal - Industrial Mineral                                      102, 153, 205
7                                Metal - Industrial Mineral - Energy                             68, 101, 137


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
