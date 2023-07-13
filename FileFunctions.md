<a name="AntiDuplicates"></a>
# Anti Duplicates

This tool is used for delete/rename duplicate files compared by checksum or name.

Data entered:
- Mode: Compare mode and action performed when duplicate detected.
- Folders (one or multiple or .idx files)

Rules:
- If config [AVE_LOAD_IDX_CHECKSUM](Config#AVE_LOAD_IDX_CHECKSUM) is set to true then files with the .idx extension passed to the folders parameter or located in folders will be loaded checksum / file lists.

IDX example:
```
C:\myfolder\2BEDB811C264279B8D4E77A24E5A9F93.jpg
C:\myfolder\34325BA7ADACEBB1DC3118C85A24373A.jpg
C:\myfolder\3CAB9728A1A1EF89C4E8FCDE8BFDD364.jpg
```



<a name="ValidateCheckSum"></a>
# Validate CheckSum

This tool is used for validate file checksum.

Data entered:
- Mode: Choose the method of checking the checksum and algorithm (optional)
- Folders (one or multiple)

Rules:
- Ignore all extensions set in [AVE_IGNORE_VALIDATE_EXTENSIONS](Config#AVE_IGNORE_VALIDATE_EXTENSIONS)
- Ignore all file names set in [AVE_IGNORE_VALIDATE_FILES](Config#AVE_IGNORE_VALIDATE_FILES)

Related tools
- [Generate names: CheckSum](FileNamesEditor#CheckSum)



<a name="RandomFileGenerator"></a>
# Random File Generator

This tool is used for generate random files.

Data entered:
- Mode (Select the file generation mode)
- Size (Size for single/multiple files depends to mode)
- Quantity (for multiple files only)
- Output (one output folder)

Rules:
- If output file already exists then tool will remove file before create new
- Created file reserves disk space
- File names will be always in following format "AVE-RANDOM-<32 bytes>.tmp"

Config:
- [AVE_WRITE_BUFFER_SIZE](Config#AVE_WRITE_BUFFER_SIZE) - write buffer size



<a name="OverwriteFoldersContent"></a>
# Overwrite folders content

This tool is used for overwrite all files in folders, without change file structure and size.

Data entered:
- Folders (one or multiple)

Rules:
- Preserve folders structure
- Preserve file size

Config:
- [AVE_WRITE_BUFFER_SIZE](Config#AVE_WRITE_BUFFER_SIZE) - write buffer size



<a name="MoveFilesWithStructure"></a>
# Move files with structure

This tool is used for move files with folder structure

Data entered:
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)
- Extensions (Empty for all, separate with spaces for multiple)
- Name filter (Empty for none, separate with spaces for multiple)

Rules:
- Preserve folders structure
- If name filter used: move only files when name contain one of filter



<a name="CopyFilesWithStructure"></a>
# Copy files with structure

This tool is used for copy files with folder structure

Data entered:
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)
- Extensions (Empty for all, separate with spaces for multiple)
- Name filter (Empty for none, separate with spaces for multiple)

Rules:
- Preserve folders structure
- If name filter used: move only files when name contain one of filter
