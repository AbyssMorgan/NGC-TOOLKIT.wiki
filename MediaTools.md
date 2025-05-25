<a id="tool-m1-0"></a>
# Merge: Video + Audio

This tool is used for merge video channel from one folder and audio from second folder.

Data entered:
- Video: (one folder: different than audio)
- Audio: (one folder: different than video)
- Output: (one folder: empty or not existing, different than video and audio)

Rules:
- Every file must have same name, video folder will be considered as the main file name set.

Support:
- Every mkvmerge supported formats



<a id="tool-m1-1"></a>
# Merge: Video + SRT

This tool is used for merge video and subtitles in .srt format.

Data entered:
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)

Rules:
- SRT file must have same name as video file (example: video.mp4 and video.srt)

Support:
- Every mkvmerge supported formats

Config:
- [SUBTITLES_LANGUAGE](Config#user-content-subtitles_language) - subtitles language code



<a id="tool-m1-2"></a>
# Avatar Generator

This tool is used for generate avatars from images.

Data entered:
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)
- Width: (0 - no resize)

Rules:
- This tool copy full directory structure

Config:
- [AVATAR_GENERATOR_VARIANTS](Config#user-content-avatar_generator_variants) - distance variants



<a id="tool-m1-3"></a>
# Fetch media info (Video)

This tool is used for get media info and write into csv format file.

Data entered:
- Input: (one folder)
- Output (one folder)
- Generate checksum if .md5 file not found

Rules:
- .csv file is saved into output folder as "MediaInfo.csv"
- Cache is saved into output folder as "MediaInfo.gz-ini"

Config:
- [CSV_SEPARATOR](Config#user-content-csv_separator) - csv separator



<a id="tool-m1-4"></a>
# Image converter

This tool is used for convert images.

Data entered:
- Mode: Choose output file format
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)

Rules:
- This tool copy full directory structure
- This tool will inform you when input folder contains unsupported files

Config:
- [COMPRESS_LEVEL_WEBP](Config#user-content-compress_level_webp)
- [COMPRESS_LEVEL_PNG](Config#user-content-compress_level_png)
- [COMPRESS_LEVEL_JPEG](Config#user-content-compress_level_jpeg)
- [COMPRESS_LEVEL_GIF](Config#user-content-compress_level_gif)



<a id="tool-m1-5"></a>
# Ident mime type

This tool is used to fix files extension by detecting mime type.

Data entered:
- Folders (one or multiple)

Rules:
- The tool will also scan files without extension



<a id="tool-m1-6"></a>
# Extract video

This tool is used to extract all video tracks from video container.

Data entered:
- Input (Folder)
- Output (Folder)

Rules:
- Add index and language suffix into file name.



<a id="tool-m1-7"></a>
# Extract audio

This tool is used to extract all audio tracks from video container.

Data entered:
- Input (Folder)
- Output (Folder)

Rules:
- Add index and language suffix into file name.



<a id="tool-m1-8"></a>
# Extract subtitles

This tool is used to extract all subtitles tracks from video container.

Data entered:
- Input (Folder)
- Output (Folder)

Rules:
- Add index and language suffix into file name.



<a id="tool-m1-9"></a>
# Validate subtitles (SRT)

This tool is used for validate subtitle files in SRT format.

Data entered:
- Folders (one or multiple)

Rules:
- Validate timecode format.
- Validate timecode range.
- Validate timestamps overlaps.



<a id="tool-m1-10"></a>
# Compare subtitles (SRT)

This tool is used for compare timestamp two sets of subtitles in SRT format.

Data entered:
- Input (Folder A)
- Input (Folder B)

Rules:
- Comparison is two side.
- Names must be same in both folders.