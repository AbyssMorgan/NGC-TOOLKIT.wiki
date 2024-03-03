<a id="EscapeDirectoryNameWWW"></a>
# Escape file name (WWW)

This tool is used for escape directory name for WWW server

Data entered:
- Folders (one or multiple)

Rules:
- Double spaces reduce
- Characters after escape: A-Z a-z 0-9 _ - .

Notice:
- Be careful to prevent use on Japanese, Chinese, Korean, etc. directory names



<a id="PrettyDirectoryName"></a>
# Pretty directory name

This tool is used for make pretty directory name.

Data entered:
- Flags (type in one line, default BC)
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Name filter (Empty for none, separate with spaces for multiple)

Rules:
- Basic replacement: (Replace _ and . and nbsp into space and replace unicode equivalents)
- Basic remove: (Remove special characters: ; @ # ~ ! $ % ^ & and unicode equivalents)
- Double spaces reduce
- If name filter used: operate only directories when name contain one of filter



<a id="AddDirectoryNamePrefixSuffix"></a>
# Add directory name prefix/suffix

This tool is used for add prefix or/and suffix into directory name

Data entered:
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Prefix (may be empty)
- Suffix (may be empty)

Rules:
- All not allowed characters replace to empty
- No action after duplicate



<a id="RemoveKeywordsFromDirectoryName"></a>
# Remove keywords from directory name

This tool is used for remove specific keywords from directory name

Data entered:
- Mode
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Mode 0: Quantity (Put numbers how much keywords you want remove)
- Mode 0: Keyword 1..N (keywords you want to remove)
- Mode 1: Keywords file

Rules:
- No action after duplicate
- Trim name after remove all keywords



<a id="InsertStringIntoDirectoryName"></a>
# Insert string into directory name

This tool is used for insert string into directory name

Data entered:
- Offset
- String (single string, may contain spaces)
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)

Rules:
- No action after duplicate
- Validate string offset per directory name



<a id="ReplaceKeywordsInDirectoryName"></a>
# Replace keywords in directory name

This tool is used for replace keywords string into replacement in directory name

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
- Validate keywords file before start