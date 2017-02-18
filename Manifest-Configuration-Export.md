This is the proposed manifest for exporting configuration options 

```json
{
  "manifest_type": "joomla.configuration.export",
  "joomla_version": "",
  "data": [
    {
      "extension_name": "",
      "extension_type": "",
      "extension_version": "",
      "config": {}
    },
    {
      "extension_name": "",
      "extension_type": "",
      "extension_version": "",
      "config": {}
    },
    {
      "extension_name": "",
      "extension_type": "",
      "extension_version": "",
      "config": {}
    },
    {
      "extension_name": "",
      "extension_type": "",
      "extension_version": "",
      "config": {}
    },
    {
      "extension_name": "",
      "extension_type": "",
      "extension_version": "",
      "config": {}
    }
  ]
}
```

Each export `<file>` has a `<exportfilename>` node that contains the name of the file that contains the JSON data for the particular export. The JSON data is generated directly from the saved configuration options in the relevant Joomla tables. 