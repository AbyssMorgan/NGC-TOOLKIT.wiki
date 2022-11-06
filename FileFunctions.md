<a name="AntiDuplicates"></a>
# Anti Duplicates

This tool is used for delete/rename duplicate files compared by checksum or name.

Data entered:
- Mode: Compare mode and action performed when duplicate detected.
- Folders (one or multiple or .idx files)

Rules:
- If config (AVE_LOAD_IDX_CHECKSUM)[Config#AVE_LOAD_IDX_CHECKSUM] is set to true then files with the .idx extension passed to the folders parameter or located in folders will be loaded checksum / file lists.

IDX example:
```
C:\myfolder\2BEDB811C264279B8D4E77A24E5A9F93.jpg
C:\myfolder\34325BA7ADACEBB1DC3118C85A24373A.jpg
C:\myfolder\3CAB9728A1A1EF89C4E8FCDE8BFDD364.jpg
```



<a name="ExtensionChange"></a>
# Extension Change

This tool is used for change files extensions.

Data entered:
- Folders (one or multiple)
- Extension old (one without dot)
- Extension new (one without dot)

Rules:
- No case sensitive



<a name="ValidateCheckSum"></a>
# Validate CheckSum

This tool is used for validate file checksum.

Data entered:
- Mode: Choose the method of checking the checksum and the algorithm (optional)
- Folders (one or multiple)

Rules:
- Ignore all extensions set in (AVE_IGNORE_VALIDATE_EXTENSIONS)[Config#AVE_IGNORE_VALIDATE_EXTENSIONS]
- Ignore all file names set in (AVE_IGNORE_VALIDATE_FILES)[Config#AVE_IGNORE_VALIDATE_FILES]

Related tools
- [Generate names: CheckSum](NamesGenerator#CheckSum})
