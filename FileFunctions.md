<a id="AntiDuplicates"></a>
# Anti Duplicates

This tool is used for delete/rename duplicate files compared by checksum or name.

Data entered:
- Mode: Compare mode and action performed when duplicate detected.
- Folders (one or multiple or .idx files)

Rules:
- If config [AVE_LOAD_IDX_CHECKSUM](Config#user-content-ave_load_idx_checksum) is set to true then files with the .idx extension passed to the folders parameter or located in folders will be loaded checksum / file lists.
- Ignore all extensions set in [AVE_IGNORE_VALIDATE_EXTENSIONS](Config#user-content-ave_ignore_validate_extensions)
- Ignore all file names set in [AVE_IGNORE_VALIDATE_FILES](Config#user-content-ave_ignore_validate_files)

IDX example:
```
C:\myfolder\2BEDB811C264279B8D4E77A24E5A9F93.jpg
C:\myfolder\34325BA7ADACEBB1DC3118C85A24373A.jpg
C:\myfolder\3CAB9728A1A1EF89C4E8FCDE8BFDD364.jpg
```



<a id="ValidateCheckSum"></a>
# Validate CheckSum

This tool is used for validate file checksum.

Data entered:
- Mode: Choose the method of checking the checksum and algorithm (optional)
- Folders (one or multiple)

Rules:
- Ignore all extensions set in [AVE_IGNORE_VALIDATE_EXTENSIONS](Config#user-content-ave_ignore_validate_extensions)
- Ignore all file names set in [AVE_IGNORE_VALIDATE_FILES](Config#user-content-ave_ignore_validate_files)

Related tools
- [Generate names: CheckSum](FileNamesEditor#CheckSum)



<a id="RandomFileGenerator"></a>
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
- [AVE_WRITE_BUFFER_SIZE](Config#user-content-ave_write_buffer_size) - write buffer size



<a id="OverwriteFoldersContent"></a>
# Overwrite folders content

This tool is used for overwrite all files in folders, without change file structure and size.

Data entered:
- Folders (one or multiple)

Rules:
- Preserve folders structure
- Preserve file size

Config:
- [AVE_WRITE_BUFFER_SIZE](Config#user-content-ave_write_buffer_size) - write buffer size



<a id="MoveFilesWithStructure"></a>
# Move files with structure

This tool is used for move files with folder structure

Data entered:
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)
- Extensions (Empty for all, separate with spaces for multiple)
- Name filter (Empty for none, separate with spaces for multiple)

Rules:
- Preserve folders structure
- If name filter used: operate only files when name contain one of filter



<a id="CopyFilesWithStructure"></a>
# Copy files with structure

This tool is used for copy files with folder structure

Data entered:
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)
- Extensions (Empty for all, separate with spaces for multiple)
- Name filter (Empty for none, separate with spaces for multiple)

Rules:
- Preserve folders structure
- If name filter used: operate only files when name contain one of filter



<a id="CloneFilesWithStructure"></a>
# Clone files with structure

This tool is used for sync files with folder structure. 

Data entered:
- Checksum algorithm
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)

Rules:
- Preserve folders structure
- Comparing files by checksum
- Can delete files/folders on output
- Can read checksum from {file_name}.{file_extension}.{checksum} file