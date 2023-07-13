<a name="CheckSum"></a>
# Generate names: CheckSum

This tool is used for rename any files into {prefix or no}{HASH}.{extension} format

Data entered
- Mode: Choose mode for operation and algorithm (optional), you can also make .idx file instead of rename files example mode: 0?l.

Config:
- [AVE_HASH_TO_UPPER](Config#AVE_HASH_TO_UPPER) - save checksum in uppercase
- [AVE_ACTION_AFTER_DUPLICATE](Config#AVE_ACTION_AFTER_DUPLICATE) - determine action after detect duplicate
- [AVE_EXTENSION_TO_LOWER](Config#AVE_EXTENSION_TO_LOWER) - determine if auto change extension to lowercase

Related tools:
- [Validate CheckSum](FileFunctions#ValidateCheckSum)
- [Anti Duplicates](FileFunctions#AntiDuplicates)
- [AVE_DATA_FOLDER](https://github.com/AbyssMorgan/AVE-PHP/wiki/config#AVE_DATA_FOLDER) - output data folder



<a name="Number"></a>
# Generate names: Number (Video/Images)

This tool is used for rename video/images files into PREFIX_{number}_{number} format.

Data entered:
- Mode: Choose mode for operation (Single: folder/{files}, Group: folder/{element}/{files})
- Folders (one or multiple)

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions
- [AVE_EXTENSIONS_PHOTO](Config#AVE_EXTENSIONS_PHOTO) - scanned image extensions
- [AVE_PART_SIZE](Config#AVE_PART_SIZE) - part size for mode: g1 and s1
- [AVE_EXTENSION_TO_LOWER](Config#AVE_EXTENSION_TO_LOWER) - determine if auto change extension to lowercase
- [AVE_PREFIX_PHOTO](Config#AVE_PREFIX_PHOTO) - prefix for images
- [AVE_PREFIX_VIDEO](Config#AVE_PREFIX_VIDEO) - prefix for videos



<a name="VideoGenerator"></a>
# Generate video: CheckSum/Resolution/Thumbnail

This tool is used for generate video CheckSum/Resolution/Thumbnail

Data entered:
- Mode: Choose mode for operation and algorithm (optional)
- Folders (one or multiple)

Rules:
- If any of step are already done, then is skipped for specific file
- All related files are renamed

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions
- [AVE_HASH_TO_UPPER](Config#AVE_HASH_TO_UPPER) - save checksum in uppercase
- [AVE_EXTENSIONS_VIDEO_FOLLOW](Config#AVE_EXTENSIONS_VIDEO) - rename related file names (.srt and .webp is automatically renamed always due to different name)
- [AVE_THUMBNAIL_COLUMN](Config#AVE_THUMBNAIL_COLUMN) - thumbnail columns
- [AVE_THUMBNAIL_ROWS](Config#AVE_THUMBNAIL_ROWS) - thumbnail rows
- [AVE_THUMBNAIL_WIDTH](Config#AVE_THUMBNAIL_WIDTH) - thumbnail total width



<a name="GenerateSeriesName"></a>
# Generate series name: S00E00 etc.

This tool is used for escape file name to S00E00 formats

Data entered:
- Folders (one or multiple)

Rules:
- Replace Season into S
- Replace Episode into E
- Format: S{number}E{number}{whatever}E{number}{whatever}.{extension} -> S{number}E{number}E{number}.{extension}
- Format: S{number}E{number}{whatever}.{extension} -> S{number}E{number}.{extension}
- Format: [S{number}.E{number}]{whatever}.{extension} -> S{number}E{number}.{extension}
- Format: [S0.E{number}]{whatever}.{extension} -> S01E{number}.{extension}
- Every not detected format are skipped

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions



<a name="EscapeFileNameWWW"></a>
# Escape file name (WWW)

This tool is used for escape file name for WWW server

Data entered:
- Folders (one or multiple)

Rules:
- Double spaces reduce
- Characters after escape: A-Z a-z 0-9 _ - .

Notice:
- Be careful to prevent use on Japanese, Chinese, Korean, etc. file names



<a name="PrettyFileName"></a>
# Pretty file name

This tool is used for make pretty file name.

Data entered:
- Folders (one or multiple)
- Flags (type in one line, default BC)

Rules:
- Basic replacement: (Replace _ and . and nbsp into space and replace unicode equivalents)
- Basic remove: (Remove special characters: ; @ # ~ ! $ % ^ & and unicode equivalents)
- Double spaces reduce



<a name="RemoveYouTubeQualityTag"></a>
# Remove YouTube quality tag

This tool is used for remove Youtube quality tag from file name, example: (128kbit_AAC)

Data entered:
- Folders (one or multiple)

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions
- [AVE_EXTENSIONS_AUDIO](Config#AVE_EXTENSIONS_AUDIO) - scanned audio extensions



<a name="SeriesEpisodeEditor"></a>
# Series episode editor

This tool is used for rename multiple series files and change season or reorder episodes

Data entered (Season editor):
- Mode
- Folder (one)
- Current season (range 00 to 99)
- New season (range 00 to 99)

Data entered (Episode editor):
- Mode
- Folder (one)
- Start (Episode, example: 01)
- End (Episode, example: 10)
- Step (example 5 or -5)

Rules:
- Filename must begin with the season and episode number in the format: S00E00{whatever}.{extension} or S00E000{whatever}.{extension}

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions
- [AVE_EXTENSIONS_VIDEO_FOLLOW](Config#AVE_EXTENSIONS_VIDEO) - scanned additional extensions



<a name="AddFileNamePrefixSuffix"></a>
# Add file name prefix/suffix

This tool is used for add prefix or/and suffix into file name

Data entered:
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Prefix (may be empty)
- Suffix (may be empty)

Rules:
- All not allowed characters replace to empty
- No action after duplicate



<a name="RemoveKeywordsFromFileName"></a>
# Remove keywords from file name

This tool is used for remove specific keywords from file name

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



<a name="InsertStringIntoFileName"></a>
# Insert string into file name

This tool is used for insert string into file name

Data entered:
- Offset
- String (single string, may contain spaces)
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)

Rules:
- No action after duplicate
- Validate string offset per file name


<a name="ReplaceKeywordsInFileName"></a>
# Replace keywords in file name

This tool is used for replace keywords string into replacement in file name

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



<a name="ExtensionChange"></a>
# Extension change

This tool is used for change files extensions.

Data entered:
- Folders (one or multiple)
- Extension old (one without dot)
- Extension new (one without dot)

Rules:
- No case sensitive
