# Config (Global)

For locate configuration file, run NGC-TOOLKIT and select tool "H 1", then edit config.ini

<table>
	<tr>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Available values</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a id="ACTION_AFTER_DUPLICATE"></a>ACTION_AFTER_DUPLICATE</td>
		<td>String</td>
		<td>RENAME</td>
		<td>RENAME / DELETE</td>
		<td>Determine action after detect duplicate</td>
	</tr>
	<tr>
		<td><a id="EXTENSIONS_VIDEO_FOLLOW"></a>EXTENSIONS_VIDEO_FOLLOW</td>
		<td>String</td>
		<td>md5 sha256 crc32 whirlpool webp srt ass vtt</td>
		<td>-</td>
		<td>Scanned additional extensions</td>
	</tr>
	<tr>
		<td><a id="IGNORE_VALIDATE_EXTENSIONS"></a>IGNORE_VALIDATE_EXTENSIONS</td>
		<td>String</td>
		<td>md5 sha256 crc32 whirlpool srt ngc-guard ngc-pat</td>
		<td>-</td>
		<td>Ignore extensions when process <a href="https://github.com/AbyssMorgan/NGC-TOOLKIT/wiki/FileFunctions#tool-f1-1">Validate CheckSum</a></td>
	</tr>
	<tr>
		<td><a id="PART_SIZE"></a>PART_SIZE</td>
		<td>Integer</td>
		<td>250</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a id="PREFIX_PHOTO"></a>PREFIX_PHOTO</td>
		<td>String</td>
		<td>IMG</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a id="PREFIX_VIDEO"></a>PREFIX_VIDEO</td>
		<td>String</td>
		<td>VID</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a id="THUMBNAIL_COLUMN"></a>THUMBNAIL_COLUMN</td>
		<td>Integer</td>
		<td>6</td>
		<td>-</td>
		<td>Determine number of thumbnail columns</td>
	</tr>
	<tr>
		<td><a id="THUMBNAIL_ROWS"></a>THUMBNAIL_ROWS</td>
		<td>Integer</td>
		<td>5</td>
		<td>-</td>
		<td>Determine number of thumbnail rows</td>
	</tr>
	<tr>
		<td><a id="THUMBNAIL_WIDTH"></a>THUMBNAIL_WIDTH</td>
		<td>Integer</td>
		<td>2048</td>
		<td>-</td>
		<td>Determine thumbnail total width</td>
	</tr>
	<tr>
		<td><a id="IGNORE_VALIDATE_FILES"></a>IGNORE_VALIDATE_FILES</td>
		<td>String</td>
		<td>desktop.ini</td>
		<td>desktop.ini;.htaccess</td>
		<td>Ignore file names when process <a href="https://github.com/AbyssMorgan/NGC-TOOLKIT/wiki/FileFunctions#tool-f1-1">Validate CheckSum</a></td>
	</tr>
	<tr>
		<td><a id="SUBTITLES_LANGUAGE"></a>SUBTITLES_LANGUAGE</td>
		<td>String</td>
		<td>PL</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a id="CHECK_FOR_UPDATES"></a>CHECK_FOR_UPDATES</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if check for updates when script init</td>
	</tr>
	<tr>
		<td><a id="CHECK_FOR_UPDATES_DAYS"></a>CHECK_FOR_UPDATES_DAYS</td>
		<td>Integer</td>
		<td>7</td>
		<td>-</td>
		<td>Determine every how many days to check for updates</td>
	</tr>
	<tr>
		<td><a id="LOG_EVENT"></a>LOG_EVENT</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if save event logs</td>
	</tr>
	<tr>
		<td><a id="LOG_ERROR"></a>LOG_ERROR</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if save error logs</td>
	</tr>
	<tr>
		<td><a id="AVATAR_GENERATOR_VARIANTS"></a>AVATAR_GENERATOR_VARIANTS</td>
		<td>String</td>
		<td>1.0 1.5 1.75 2.0 2.5</td>
		<td>Float separated by a space</td>
		<td>Avatar generator distance variants</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS_LEVEL"></a>BACKUP_COMPRESS_LEVEL</td>
		<td>Integer</td>
		<td>5</td>
		<td>0 - 9</td>
		<td>Compression level</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS_TYPE"></a>BACKUP_COMPRESS_TYPE</td>
		<td>String</td>
		<td>7z</td>
		<td>7z / zip / bzip2 / gzip / tar / wim / xz</td>
		<td>Compression type</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS_METHOD"></a>BACKUP_COMPRESS_METHOD</td>
		<td>String</td>
		<td>lzma2</td>
		<td>lzma / lzma2 / ppmd / bzip2 / deflate</td>
		<td>Compression algorithm used by the archiver</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS_DICTIONARY_SIZE"></a>BACKUP_COMPRESS_DICTIONARY_SIZE</td>
		<td>String</td>
		<td>32M</td>
		<td>64K / 1M / 2M / 4M / 8M / 16M / 32M / 64M / 128M</td>
		<td>Dictionary size used by the compression algorithm (higher = better compression, more RAM)</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS_WORD_SIZE"></a>BACKUP_COMPRESS_WORD_SIZE</td>
		<td>Integer</td>
		<td>32</td>
		<td>8 – 273</td>
		<td>Number of fast bytes (word size) used during compression</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS_SOLID_BLOCK"></a>BACKUP_COMPRESS_SOLID_BLOCK</td>
		<td>Boolean</td>
		<td>off</td>
		<td>on / off</td>
		<td>Enables or disables solid compression block</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS_MAX_THREADS"></a>BACKUP_COMPRESS_MAX_THREADS</td>
		<td>Integer</td>
		<td>1</td>
		<td>1 – number of CPU threads</td>
		<td>Maximum number of CPU threads used for compression</td>
	</tr>
	<tr>
		<td><a id="OPEN_LOG_EVENT"></a>OPEN_LOG_EVENT</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Specify whether the event log should be opened after the task is completed</td>
	</tr>
	<tr>
		<td><a id="CSV_SEPARATOR"></a>CSV_SEPARATOR</td>
		<td>String</td>
		<td>;</td>
		<td>-</td>
		<td>CSV Separator</td>
	</tr>
	<tr>
		<td><a id="WRITE_BUFFER_SIZE"></a>WRITE_BUFFER_SIZE</td>
		<td>String</td>
		<td>64 KiB</td>
		<td>Integer + unit: B, KiB, MiB, GiB, TiB, PiB, EiB, ZiB, YiB</td>
		<td>Determine how much bytes will be buffered before write into file</td>
	</tr>
	<tr>
		<td><a id="COMPRESS_LEVEL_WEBP"></a>COMPRESS_LEVEL_WEBP</td>
		<td>Integer</td>
		<td>90</td>
		<td>-</td>
		<td>Determine compress quality</td>
	</tr>
	<tr>
		<td><a id="COMPRESS_LEVEL_PNG"></a>COMPRESS_LEVEL_PNG</td>
		<td>Integer</td>
		<td>100</td>
		<td>-</td>
		<td>Determine compress quality</td>
	</tr>
	<tr>
		<td><a id="COMPRESS_LEVEL_JPEG"></a>COMPRESS_LEVEL_JPEG</td>
		<td>Integer</td>
		<td>90</td>
		<td>-</td>
		<td>Determine compress quality</td>
	</tr>
	<tr>
		<td><a id="COMPRESS_LEVEL_GIF"></a>COMPRESS_LEVEL_GIF</td>
		<td>Integer</td>
		<td>100</td>
		<td>-</td>
		<td>Determine compress quality</td>
	</tr>
	<tr>
		<td><a id="COLOR"></a>COLOR</td>
		<td>String</td>
		<td>9F</td>
		<td>Windows CMD colors palette</td>
		<td>Sets the color of the console</td>
	</tr>
</table>

# Config (Windows)

<table>
	<tr>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Available values</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a id="LOG_FOLDER"></a>LOG_FOLDER</td>
		<td>String</td>
		<td>%LOCALAPPDATA%\NGC-TOOLKIT\Logs</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a id="DATA_FOLDER"></a>DATA_FOLDER</td>
		<td>String</td>
		<td>%LOCALAPPDATA%\NGC-TOOLKIT\Data</td>
		<td>-</td>
		<td>Folder for generated data</td>
	</tr>
	<tr>
		<td><a id="VOLUME_INFO_SEARCH_FOLDERS"></a>VOLUME_INFO_SEARCH_FOLDERS</td>
		<td>String</td>
		<td>null</td>
		<td>Separate with ; for multiple values</td>
		<td>Folder for search volumes</td>
	</tr>
</table>

# Config (Linux)

<table>
	<tr>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Available values</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a id="LOG_FOLDER"></a>LOG_FOLDER</td>
		<td>String</td>
		<td>$HOME/.local/share/NGC-TOOLKIT</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a id="DATA_FOLDER"></a>DATA_FOLDER</td>
		<td>String</td>
		<td>$HOME/.config/NGC-TOOLKIT/Data</td>
		<td>-</td>
		<td>Folder for generated data</td>
	</tr>
	<tr>
		<td><a id="OPEN_FILE_BINARY"></a>OPEN_FILE_BINARY</td>
		<td>String</td>
		<td>xdg-open | nautilus | dolphin</td>
		<td>-</td>
		<td>Determine GUI program for open files</td>
	</tr>
	<tr>
		<td><a id="VOLUME_INFO_SEARCH_FOLDERS"></a>VOLUME_INFO_SEARCH_FOLDERS</td>
		<td>String</td>
		<td>/media;/mnt</td>
		<td>Separate with ; for multiple values</td>
		<td>Folder for search volumes</td>
	</tr>
</table>

# Config (Mac OS)

<table>
	<tr>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Available values</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a id="LOG_FOLDER"></a>LOG_FOLDER</td>
		<td>String</td>
		<td>$HOME/Library/Logs/NGC-TOOLKIT</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a id="DATA_FOLDER"></a>DATA_FOLDER</td>
		<td>String</td>
		<td>$HOME/Library/Application Support/NGC-TOOLKIT/Data</td>
		<td>-</td>
		<td>Folder for generated data</td>
	</tr>
	<tr>
		<td><a id="OPEN_FILE_BINARY"></a>OPEN_FILE_BINARY</td>
		<td>String</td>
		<td>xdg-open | nautilus | dolphin</td>
		<td>-</td>
		<td>Determine GUI program for open files</td>
	</tr>
	<tr>
		<td><a id="VOLUME_INFO_SEARCH_FOLDERS"></a>VOLUME_INFO_SEARCH_FOLDERS</td>
		<td>String</td>
		<td>/media;/mnt</td>
		<td>Separate with ; for multiple values</td>
		<td>Folder for search volumes</td>
	</tr>
</table>