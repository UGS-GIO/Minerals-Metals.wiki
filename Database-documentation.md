# 1. Database Name - Data locations

**Original data** from Energy Minerals is located at: M:\Shared drives\UGS_Energy Mineral\Webmap_MinResc

**Reviewed GIS data** is located at: "M:\Shared drives\UGS_Shared\Web Services\Projects\BLM Mineral Resources\Mineral_Data.gdb"

**Working map**: 

**Final map**: Geology Server \html\apps\blm_mineral\mxd\MineralApp.mapx"

# 2. Schema


# 3. Permissions

The feature service is an editable layer, while the app's feature service view is not editable. The feature service can only be edited by the data manager right now, but can be shared to other members of the application if needed. 


# 4. Workflow

The Energy and Minerals group provides raw data. The raw data is reviewed by the GIS Manager and projected into the WGS 84 aux sphere. Once the GIS Manager reviews the data, the data is added to the working map and symbolized. The data manager checks to see if the PDF attachments are with the Mining Districts and the WSA BLM Land Assessment layer. The attribute table is modified to sentence case when the App is going to show that field. Once the working map is finished, all data is moved over to the Geology Server final map. The data from this map is published as a feature service on AGOL. 

# 5. Update schedule

Once a year

# 6. Data services

https://github.com/UGS-GIO/Minerals-Metals/wiki/Data-Service-locations
