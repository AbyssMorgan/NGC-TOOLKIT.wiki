<a id="tool-m2-0"></a>
# Sort by quality (Video/Images)

This tool is used for sort video/images by resolution / quality.

Data entered:
- Mode (Select a sort mode: Orientation: 'Vertical / Horizontal / Square' or/and Quality: 17280p .. 144p)
- Folders (one or multiple)

Rules:
- The output directory will be created in processed file folder.



<a id="tool-m2-1"></a>
# Sort by colors count (Images)

This tool is used for sort images by color count.

Data entered:
- Folders (one or multiple)

Rules:
- The output directory will be created in processed file folder.



<a id="tool-m2-2"></a>
# Sort by duration (Video/Audio)

This tool is used for sort video/audio by duration.

Data entered:
- Interval (time interval)
- Folders (one or multiple)

Rules:
- The output directory will be created in processed file folder.
- All related files are renamed

Config:
- [EXTENSIONS_VIDEO_FOLLOW](Config#user-content-extensions_video) - rename related file names (.srt and .webp is automatically renamed always due to different name)



<a id="tool-m2-3"></a>
# Sort by animated (Images)

This tool is used for split .gif/.webp/.apng with animation and without animation.

Data entered:
- Folders (one or multiple)

Rules:
- The output directory will be created in processed file folder.



<a id="tool-m2-4"></a>
# Sort by monochrome (Images)

This tool is used for separate images in monochrome style.

Data entered:
- Folders (one or multiple)

Rules:
- Generate two folders inside every last target file folder: Monochrome and Normal



<a id="tool-m2-5"></a>
# Sort by auto detect series name (Video)

This tool is used for sort series files by detect name prefix before S00E00 tag.

Data entered:
- Input: (one folder)

Rules:
- The output directory will be created in processed file folder.