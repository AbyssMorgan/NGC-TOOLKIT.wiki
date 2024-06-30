<a id="mergevideoaudio"></a>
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



<a id="mediatools"></a>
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
- [AVE_SUBTITLES_LANGUAGE](Config#user-content-ave_subtitles_language) - subtitles language code



<a id="avatargenerator"></a>
# Avatar Generator

This tool is used for generate avatars from images.

Data entered:
- Input: (one folder: different than output)
- Output: (one folder: empty or not existing, different than input)
- Width: (0 - no resize)

Rules:
- This tool copy full directory structure

Config:
- [AVE_EXTENSIONS_PHOTO](Config#user-content-ave_extensions_photo) - scanned image extensions
- [AVE_AVATAR_GENERATOR_VARIANTS](Config#user-content-ave_avatar_generator_variants) - distance variants



<a id="videofetchmediainfo"></a>
# Video: Fetch media info

This tools is used for get media info and write into csv format file

Data entered:
- Input: (one folder)
- Output (Empty, same as input)
- Generate checksum if .md5 file not found

Rules:
- .csv file is saved into output folder as "AveMediaInfo.csv"
- Cache is saved into output folder as "AveMediaInfo.gz-ini"

Config:
- [AVE_EXTENSIONS_VIDEO](Config#user-content-ave_extensions_video) - scanned video extensions (Can be extended with all ffmpeg supported extensions)
- [AVE_CSV_SEPARATOR](Config#user-content-ave_csv_separator) - csv separator
- [AVE_QUALITY_SUFFIX](Config#user-content-ave_quality_suffix) - quality suffix



<a id="imageconverter"></a>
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
- [AVE_EXTENSIONS_PHOTO](Config#user-content-ave_extensions_photo) - scanned image extensions
- [AVE_COMPRESS_LEVEL_WEBP](Config#user-content-ave_compress_level_webp)
- [AVE_COMPRESS_LEVEL_PNG](Config#user-content-ave_compress_level_png)
- [AVE_COMPRESS_LEVEL_JPEG](Config#user-content-ave_compress_level_jpeg)
- [AVE_COMPRESS_LEVEL_GIF](Config#user-content-ave_compress_level_gif)



<a id="identmimetypeimages"></a>
# Ident mime type: Images

This tool is used to fix image extension by detecting mime type

Data entered:
- Folders (one or multiple, you can add more after confirm due to console limitations)

Rules:
- The tool will also scan files without extension

Config:
- [AVE_EXTENSIONS_PHOTO](Config#user-content-ave_extensions_photo) - scanned image extensions