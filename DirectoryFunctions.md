<a id="DeleteEmptyFolders"></a>
# Delete empty folders

This tool is used for recursive delete all empty directories.

Data entered:
- Folders (one or multiple)



<a id="ForceLoadIcon"></a>
# Force load icon \(desktop.ini\)

This tool is used for force load icons on Windows set in desktop.ini

Data entered:
- Folders (one or multiple)



<a id="CountFiles"></a>
# Count files in every folder

This tool is used for count files in every directory and subdirectories.

Data entered:
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)

Config:
- [AVE_CSV_SEPARATOR](Config#user-content-ave_csv_separator) - csv separator
- [AVE_DATA_FOLDER](Config#user-content-ave_data_folder) - output data folder

Example results:
```
"1" "B:\test\folder1"
"1" "B:\test\folder2\folder3"
"1" "B:\test\folder2"
"1" "B:\test"
```



<a id="CloneFolderStructure"></a>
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
