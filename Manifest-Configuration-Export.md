This is the proposed manifest for exporting configuration options 

```xml
<?xml version="1.0" encoding="utf-8"?>
<extension type="configuration" version="1.0">
    <name></name>
    <creationDate>2016-07-03 14:15:00</creationDate>
    <copyright></copyright>
    <license></license>
    <author></author>
    <authorEmail></authorEmail>
    <authorUrl></authorUrl>
    <version></version>
    <description></description>
    
    <sourcejoomlaversion></sourcejoomlaversion>

	<configuration>
		<file>
			<extensiontype>component</extensiontype>
			<extensionname>com_content</extensionname>
			<extensionversion>1.0.1</extensionversion>
			<exportfilename>com_content.json</exportfilename>
		</file>
		<file>
			<extensiontype>global</extensiontype>
			<extensionname></extensionname>
			<extensionversion></extensionversion>
			<exportfilename>global.json</exportfilename>
		</file>
		<file>
			<extensiontype>component</extensiontype>
			<extensionname>com_jgive</extensionname>
			<extensionversion>2.3.4</extensionversion>
			<exportfilename>com_jgive.json</exportfilename>
		</file>
		<file>
			<extensiontype>plugin</extensiontype>			
			<extensionname>plg_system_invitex</extensionname>
			<extensionfolder>system</extensionfolder>
			<extensionversion>1.6.7</extensionversion>
			<exportfilename>plg_system_invitex.json</exportfilename>
		</file>
	</configuration>
</extension>
```

Each export `<file>` has a `<exportfilename>` node that contains the name of the file that contains the JSON data for the particular export. The JSON data is generated directly from the saved configuration options in the relevant Joomla tables. 