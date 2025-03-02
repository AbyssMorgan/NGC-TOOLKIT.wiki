<a id="sortdate"></a>
# Sort Files: Date

This tool is used for sort files by modification date.

Data entered:
- Mode (Date format)
- Separator
- Folders (one or multiple)

Rules:
- The extension directory will be created in the specified input folder.



<a id="sortextension"></a>
# Sort Files: Extension

This tool is used for sort files by extension.

Data entered:
- Folders (one or multiple)

Rules:
- The extension directory will be created in the specified input folder.



<a id="sortgifanimated"></a>
# Sort GIF/WEBP: Animated/NotAnimated

This tool is used for split .gif/.webp with animation and without animation

Data entered:
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.



<a id="sortmediaquality"></a>
# Sort Media: Quality

This tool is used for sort video/images by resolution / quality.

Data entered:
- Mode (Select a sort mode: Orientation: 'Vertical / Horizontal / Square' or/and Quality: 17280p .. 144p)
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.

Config:
- [EXTENSIONS_VIDEO](Config#user-content-extensions_video) - scanned video extensions (Can be extended with all ffmpeg supported extensions)
- [EXTENSIONS_PHOTO](Config#user-content-extensions_photo) - scanned image extensions
- [QUALITY_SUFFIX](Config#user-content-quality_suffix) - quality suffix



<a id="sortimagescolor"></a>
# Sort Images: Colors count

This tool is used for sort images by color count.

Data entered:
- Folders (one or multiple)

Rules:
- The output directory will be created in processed file folder.

Config:
- [EXTENSIONS_PHOTO](Config#user-content-extensions_photo) - scanned image extensions



<a id="sortvideosautodetectseriesname"></a>
# Sort Videos: Auto detect series name

This tool is used for sort series files by detect name prefix before S00E00 tag

Data entered:
- Input: (one folder)

Rules:
- The output directory will be created in processed file folder.

Config:
- [EXTENSIONS_VIDEO](Config#user-content-extensions_video) - scanned video extensions (Can be extended with all ffmpeg supported extensions)



<a id="sortmediaduration"></a>
# Sort Media: Duration

This tool is used for sort video/audio by duration.

Data entered:
- Interval (time interval)
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.
- All related files are renamed

Config:
- [EXTENSIONS_VIDEO](Config#user-content-extensions_video) - scanned video extensions (Can be extended with all ffmpeg supported extensions)
- [EXTENSIONS_AUDIO](Config#user-content-extensions_audio) - scanned audio extensions (Can be extended with all ffmpeg supported extensions)
- [EXTENSIONS_VIDEO_FOLLOW](Config#user-content-extensions_video) - rename related file names (.srt and .webp is automatically renamed always due to different name)



<a id="sortfilessize"></a>
# Sort Files: Size

This tool is used for sort files by file size.

Data entered:
- Size (size interval)
- Add numeric prefix for better sort folders (determine if add 000000 numeric prefix for ability to sort in file explorer)
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.
- If file size is 100 KiB and you determine interval 256 KiB then the file will be moved in a folder named 256.00 KiB



<a id="sortfoldersquantity"></a>
# Sort Folders: Items quantity (First parent)

This tool is used for sort the first sub folder by the number of files inside.

Data entered:
- Quantity interval
- Folders (one or multiple)

Rules:
- The output directory will be created in the specified input folder.
- If files quantity is 20 and you determine interval 25 then the file will be moved in a folder named 25
- Only first sub folder inside input will be processed



<a id="sortimagesmonochrome"></a>
# Sort Images: Monochrome

This tool is used for separate images in monochrome style.

Data entered:
- Folders (one or multiple)

Rules:
- Generate two folders inside every last target file folder: Monochrome and Normal

Config:
- [EXTENSIONS_PHOTO](Config#user-content-extensions_photo) - scanned image extensions