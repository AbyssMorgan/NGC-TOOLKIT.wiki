<a name="DeleteEmptyFolders"></a>
# Delete empty folders

This tool is used for recursive delete all empty directories.

Data entered:
- Folders (one or multiple)



<a name="ForceLoadIcon"></a>
# Force load icon \(desktop.ini\)

This tool is used for force load icons on Windows set in desktop.ini

Data entered:
- Folders (one or multiple)



<a name="CountFiles"></a>
# Count files in every folder

This tool is used for count files in every directory and subdirectories.

Data entered:
- Extensions (empty for all or many separated by a space)
- Folders (one or multiple)

Config:
- [AVE_FILE_COUNT_FORMAT](Config#AVE_FILE_COUNT_FORMAT) - output file format
- [AVE_DATA_FOLDER](https://github.com/AbyssMorgan/AVE-PHP/wiki/config#AVE_DATA_FOLDER) - output data folder

Example results:
```
"1" "B:\test\folder1"
"1" "B:\test\folder2\folder3"
"1" "B:\test\folder2"
"1" "B:\test"
```



<a name="CloneFolderStructure"></a>
# Clone folder structure

This tool is used for copy the complete directory structure.

Data entered:
- Input folder
- Output folder

Example if you choose folder C:\\test with structure:
```
C:\test
├───folder1
└───folder2
    └───folder3
```

Then entering the output as C:\\new you got:
```
C:\new
├───folder1
└───folder2
    └───folder3
```
