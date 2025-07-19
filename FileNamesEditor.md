<a id="tool-f3-0"></a>
# Generate names: CheckSum

This tool is used for rename any files into {prefix or no}{HASH}.{extension} format.

Data entered
- Mode: Choose mode for operation and algorithm (optional), you can also make .idx file instead of rename files example mode: 0?l.

Rules:
- Ignore all extensions set in [IGNORE_VALIDATE_EXTENSIONS](Config#user-content-ignore_validate_extensions)
- Ignore all file names set in [IGNORE_VALIDATE_FILES](Config#user-content-ignore_validate_files)

Config:
- [ACTION_AFTER_DUPLICATE](Config#user-content-action_after_duplicate) - determine action after detect duplicate

Related tools:
- [Validate CheckSum](FileFunctions#tool-f1-1)
- [Anti Duplicates](FileFunctions#tool-f1-0)
- [DATA_FOLDER](Config#user-content-data_folder) - output data folder



<a id="tool-f3-1"></a>
# Generate names: Number (Video/Images)

This tool is used for rename video/images files into PREFIX_{number}_{number} format.

Data entered:
- Mode: Choose mode for operation (Single: folder/{files}, Group: folder/{element}/{files})
- Folders (one or multiple)

Config:
- [PART_SIZE](Config#user-content-part_size) - part size for mode: g1 and s1
- [PREFIX_PHOTO](Config#user-content-prefix_photo) - prefix for images
- [PREFIX_VIDEO](Config#user-content-prefix_video) - prefix for videos



<a id="tool-f3-2"></a>
# Generate video: CheckSum/Resolution/Thumbnail

This tool is used for generate video CheckSum/Resolution/Thumbnail.

Data entered:
- Mode: Choose mode for operation and algorithm (optional)
- Folders (one or multiple)

Rules:
- If any of step are already done, then is skipped for specific file
- All related files are renamed

Config:
- [EXTENSIONS_VIDEO_FOLLOW](Config#user-content-extensions_video) - rename related file names (.srt and .webp is automatically renamed always due to different name)
- [THUMBNAIL_COLUMN](Config#user-content-thumbnail_column) - thumbnail columns
- [THUMBNAIL_ROWS](Config#user-content-thumbnail_rows) - thumbnail rows
- [THUMBNAIL_WIDTH](Config#user-content-thumbnail_width) - thumbnail total width



<a id="tool-f3-3"></a>
# Generate series name: S00E00, S00E00-E00, SP00E00, SP00E00-E00 etc.

This tool is used for escape file name to S00E00 format.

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
- subtitles file names also will change



<a id="tool-f3-4"></a>
# Escape file name (WWW)

This tool is used for escape file name for WWW server.

Data entered:
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)

Rules:
- Double spaces reduce
- Characters after escape: A-Z a-z 0-9 _ - .

Notice:
- Be careful to prevent use on Japanese, Chinese, Korean, etc. file names



<a id="tool-f3-5"></a>
# Pretty file name

This tool is used for make pretty file name.

Data entered:
- Flags (type in one line, default BC)
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Name filter (Empty for none, separate with spaces for multiple)

Rules:
- Basic replacement: (Replace _ and . and nbsp into space and replace unicode equivalents)
- Basic remove: (Remove special characters: ; @ # ~ ! $ % ^ & and unicode equivalents)
- Double spaces reduce
- If name filter used: operate only files when name contain one of filter



<a id="tool-f3-6"></a>
# Remove YouTube quality tag

This tool is used for remove Youtube quality tag from file name, example: (128kbit_AAC).

Data entered:
- Folders (one or multiple)



<a id="tool-f3-7"></a>
# Series episode editor

This tool is used for rename multiple series files and change season or reorder episodes.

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
- [EXTENSIONS_VIDEO_FOLLOW](Config#user-content-extensions_video) - scanned additional extensions



<a id="tool-f3-8"></a>
# Add file name prefix/suffix

This tool is used for add prefix or/and suffix into file name.

Data entered:
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)
- Prefix (may be empty)
- Suffix (may be empty)

Rules:
- All not allowed characters replace to empty
- No action after duplicate



<a id="tool-f3-9"></a>
# Remove keywords from file name

This tool is used for remove specific keywords from file name.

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



<a id="tool-f3-10"></a>
# Insert string into file name

This tool is used for insert string into file name.

Data entered:
- Offset
- String (single string, may contain spaces)
- Folders (one or multiple)
- Extensions (Empty for all, separate with spaces for multiple)

Rules:
- No action after duplicate
- Validate string offset per file name



<a id="tool-f3-11"></a>
# Replace keywords in file name

This tool is used for replace keywords string into replacement in file name.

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



<a id="tool-f3-12"></a>
# Extension change

This tool is used for change files extensions.

Data entered:
- Folders (one or multiple)
- Extension old (one without dot)
- Extension new (one without dot)

Rules:
- No case sensitive
