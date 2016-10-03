# Export

## About
This tools enables you to export your MongoDB data as either "CSV" or "JSON" format, remotely. Instead of having to connect on the actual machine to export the data, you can export it remotely, using the format you want, and even defining your own query (in case you only want to export a sub-set of the data)

When exporting to "CSV" you have to pass a XML file with the "Exporting Layout", so that the program will know which fields to export. This file is necessary because it also allows you to customize the delimiter of the "CSV", so as the delimiter of the "List" fields. Other than that, you may also define that a certain field is "Mandatory", so if a certain record doesn't contains the field specified, it will be skipped and not will be added to the output file.

The "JSON" exporting is much simpler, you only have to specify that the format will be "JSON" (see examples bellow). Each record will be exported "As Is" (with no formatting changes, no selection of fields), one per line of the output file.

For a "Sample" of how a "Fields XML" file looks like check the folder ["SampleFieldsInput"] for an example.

## Parameters

* -h : Shows Help

* -format : Either 'CSV' or 'JSON' is accepted. If no value is received, it will default to 'JSON'

* -collection : Name of the collection that will be exported (no default value here. This is mandatory)

* -export-config-path : In case your export is 'CSV', this is needed. It's not needed for JSON exports. (For more on what's the format of the "Export Config" file, check this folder : ["SampleFieldsInput"])

## Examples of Usage

* Exporting a collection named "AwesomeDataCollection" as "JSON"

>Export.exe -collection "AwesomeDataCollection" -format "JSON"

or (for short)

>Export.exe -collection "AwesomeDataCollection"

* Exporting a collection named "AwesomeDataCollection" as "CSV"

>Export.exe -collection "AwesomeDataCollection" -format "CSV" -export-config-path "c:\\MyConfig.xml"

["SampleFieldsInput"]:https://github.com/MarcelloLins/MongoTools/blob/master/MongoTools/Export/SampleFieldsInput/PlayStoreFields.xml
