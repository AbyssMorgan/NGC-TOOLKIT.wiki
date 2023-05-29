<a name="MergeVideoAudio"></a>
# Merge:  Video + Audio

This tool is used for merge video channel from one folder and audio from second folder.

Data entered:
- Video:  (one folder: different than audio)
- Audio:  (one folder: different than video)
- Output: (one folder: empty or not existing, different than video and audio)

Rules:
- Every file must have same name, video folder will be considered as the main file name set.

Support:
- Every mkvmerge supported formats



<a name="MediaTools"></a>
# Merge:  Video + SRT

This tool is used for merge video and subtitles in .srt format.

Data entered:
- Input:  (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)

Rules:
- SRT file must have same name as video file (example: video.mp4 and video.srt)

Support:
- Every mkvmerge supported formats

Config:
- [AVE_SUBTITLES_LANGUAGE](Config#AVE_SUBTITLES_LANGUAGE) - subtitles language code



<a name="AvatarGenerator"></a>
# Avatar Generator

This tool is used for generate avatars from images.

Data entered:
- Input:  (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)
- Width: (0 - no resize)

Rules:
- This tool copy full directory structure

Config:
- [AVE_EXTENSIONS_PHOTO](Config#AVE_EXTENSIONS_PHOTO) - scanned image extensions
- [AVE_AVATAR_GENERATOR_VARIANTS](Config#AVE_AVATAR_GENERATOR_VARIANTS) - distance variants



<a name="VideoFetchMediaInfo"></a>
# Video: Fetch media info

This tools is used for get media info and write into csv format file

Data entered:
- Input:  (one folder)

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions (Can be extended with all ffmpeg supported extensions)
- [AVE_CSV_SEPARATOR](Config#AVE_CSV_SEPARATOR) - csv separator
- [AVE_QUALITY_SUFFIX_HORIZONTAL](Config#AVE_QUALITY_SUFFIX_HORIZONTAL) - quality suffix
- [AVE_QUALITY_SUFFIX_VERTICAL](Config#AVE_QUALITY_SUFFIX_VERTICAL) - quality suffix
- [AVE_QUALITY_SUFFIX_SQUARE](Config#AVE_QUALITY_SUFFIX_SQUARE) - quality suffix
- [AVE_DATA_FOLDER](https://github.com/AbyssMorgan/AVE-PHP/wiki/config#AVE_DATA_FOLDER) - output data folder



<a name="ImageConverter"></a>
# Image Converter

This tool is used for convert images.

Data entered:
- Mode:   Choose output file format
- Input:  (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)

Rules:
- This tool copy full directory structure
- This tool will inform you when input folder contains unsupported files

Config:
- [AVE_EXTENSIONS_PHOTO](Config#AVE_EXTENSIONS_PHOTO) - scanned image extensions
