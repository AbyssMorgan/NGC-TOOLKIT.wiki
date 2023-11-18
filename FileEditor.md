<a id="ReplaceKeywordsInFiles"></a>
# Replace keywords in files

This tool is used for replace keywords string into replacement inside text files

Data entered:
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Keywords file (text file contains replacement)

Example keywords file:
```
"Alfa A1" "Beta B2"
Delta Gamma
```

Rules:
- Prevent write file while nothing changed
- Validate keywords file before start



<a id="RemoveKeywordsInFiles"></a>
# Remove keywords in files

This tool is used for remove keywords string inside text files

Data entered:
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Keywords file (text file contains keywords)

Example keywords file:
```
"Alfa A1"
"Beta B2"
Delta
Gamma
```

Rules:
- Prevent write file while nothing changed



<a id="RemoveDuplicateLinesInFile"></a>
# Remove duplicate lines in file

This tool is used for remove duplicate lines inside text files

Data entered:
- Single text file
- Ignore empty lines comparison

Rules:
- Validate if file is text file
- Prevent write file while nothing changed
- Preserve UTF-8 BOM
- Preserve first detected EOL



<a id="SplitFileByLinesCount"></a>
# Split file by lines count

This tool is used for split text file by lines count

Data entered:
- Lines limit
- Single text file

Rules:
- Validate if file is text file
- Preserve UTF-8 BOM in all spilited files
- Preserve first detected EOL
- Preserve original file
- Generates files with the following names \<original_name\>_\<6_digit_part_id\>.\<extension\>



<a id="SplitFileBySize"></a>
# Split file by size \(Binary\)

This tool is used for split file by bytes

Data entered:
- Size (The maximum size of each part)
- Single file

Rules:
- Preserve original file
- Generates files with the following names \<original_name\>_\<6_digit_part_id\>.\<extension\>

<a id="ReverseFileLines"></a>
# Reverse text file lines

This tool is used for reverse text file lines

Data entered:
- Single text file

Rules:
- Validate if file is text file
- Preserve UTF-8 BOM
- Preserve first detected EOL
- Overwrite original file



<a id="prettyfilecontent"></a>
# Pretty file content

This tool is equivalent to [Pretty file name](FileNamesEditor#user-content-prettyfilename), except that it operates on the content of the file

Data entered:
- Flags (type in one line, default BC)
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Name filter (Empty for none, separate with spaces for multiple)

Rules:
- Basic replacement: (Replace _ and . and nbsp into space and replace unicode equivalents)
- Basic remove: (Remove special characters: ; @ # ~ ! $ % ^ & and unicode equivalents)
- If name filter used: operate only files when name contain one of filter
