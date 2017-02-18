This is the proposed manifest for exporting configuration options 

```json
{
  "export_type": "joomla.configuration.export",
  "export_date": "",
  "joomla_version": "",
  "data": [
    {
      "extension_name": "com_jgive",
      "extension_type": "component",
      "extension_element": "com_jgive",
      "extension_folder": "",
      "extension_version": "",
      "config": {}
    },
    {
      "extension_name": "plg_authentication_gmail",
      "extension_type": "plugin",
      "extension_element": "gmail",
      "extension_folder": "authentication",
      "extension_version": "",
      "config": {}
    },
    {
      "extension_name": "com_content",
      "extension_type": "component",
      "extension_element": "com_content",
      "extension_folder": "",
      "extension_version": "",
      "config": {}
    }
  ]
}
```

Each export `<file>` has a `<exportfilename>` node that contains the name of the file that contains the JSON data for the particular export. The JSON data is generated directly from the saved configuration options in the relevant Joomla tables. 