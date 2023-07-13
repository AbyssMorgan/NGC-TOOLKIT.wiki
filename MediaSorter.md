<a name="SortDate"></a>
# Sort Files: Date

This tool is used for sort files by modification date.

Data entered:
- Mode (Date format)
- Separator
- Folders (one or multiple)

Rules:
- The extension directory will be created in the specified input folder.



<a name="SortExtension"></a>
# Sort Files: Extension

This tool is used for sort files by extension.

Data entered:
- Folders (one or multiple)

Rules:
- The extension directory will be created in the specified input folder.



<a name="SortGifAnimated"></a>
# Sort Gif: Animated

This tool is used for split .gif with animation and without animation

Data entered:
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.



<a name="SortMediaQuality"></a>
# Sort Media: Quality

This tool is used for sort video/images by resolution / quality.

Data entered:
- Mode (Select a sort mode: Orientation: 'Vertical / Horizontal / Square' or/and Quality: 17280p .. 144p)
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions (Can be extended with all ffmpeg supported extensions)
- [AVE_EXTENSIONS_PHOTO](Config#AVE_EXTENSIONS_PHOTO) - scanned image extensions
- [AVE_QUALITY_SUFFIX_HORIZONTAL](Config#AVE_QUALITY_SUFFIX_HORIZONTAL) - quality suffix
- [AVE_QUALITY_SUFFIX_VERTICAL](Config#AVE_QUALITY_SUFFIX_VERTICAL) - quality suffix
- [AVE_QUALITY_SUFFIX_SQUARE](Config#AVE_QUALITY_SUFFIX_SQUARE) - quality suffix



<a name="SortImagesColor"></a>
# Sort Images: Colors count

This tool is used for sort images by color count.

Data entered:
- Folders (one or multiple)

Rules:
- The output directory will be created in processed file folder.

Config:
- [AVE_EXTENSIONS_PHOTO](Config#AVE_EXTENSIONS_PHOTO) - scanned image extensions



<a name="SortVideosAutoDetectSeriesName"></a>
# Sort Videos: Auto detect series name

This tool is used for sort series files by detect name prefix before S00E00 tag

Data entered:
- Input: (one folder)

Rules:
- The output directory will be created in processed file folder.

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions (Can be extended with all ffmpeg supported extensions)



<a name="SortMediaDuration"></a>
# Sort Media: Duration

This tool is used for sort video/audio by duration.

Data entered:
- Interval (time interval)
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.
- All related files are renamed

Config:
- [AVE_EXTENSIONS_VIDEO](Config#AVE_EXTENSIONS_VIDEO) - scanned video extensions (Can be extended with all ffmpeg supported extensions)
- [AVE_EXTENSIONS_AUDIO](Config#AVE_EXTENSIONS_AUDIO) - scanned audio extensions (Can be extended with all ffmpeg supported extensions)
- [AVE_EXTENSIONS_VIDEO_FOLLOW](Config#AVE_EXTENSIONS_VIDEO) - rename related file names (.srt and .webp is automatically renamed always due to different name)
