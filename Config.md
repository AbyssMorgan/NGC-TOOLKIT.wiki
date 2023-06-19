# Config

For locate configuration file, run AVE-PHP and select tool H.1, then edit config.ini

<table>
	<tr>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Available values</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a name="AVE_ACTION_AFTER_DUPLICATE"></a>AVE_ACTION_AFTER_DUPLICATE</td>
		<td>Enum</td>
		<td>RENAME</td>
		<td>RENAME / DELETE</td>
		<td>Determine action after detect duplicate</td>
	</tr>
	<tr>
		<td><a name="AVE_DATA_FOLDER"></a>AVE_DATA_FOLDER</td>
		<td>String</td>
		<td>%LOCALAPPDATA%\AVE\Data</td>
		<td>-</td>
		<td>Folder for generated data</td>
	</tr>
	<tr>
		<td><a name="AVE_EXTENSIONS_PHOTO"></a>AVE_EXTENSIONS_PHOTO</td>
		<td>String</td>
		<td>bmp avif gd2 gd gif jpeg jpg png tga wbmp webp xbm xpm</td>
		<td>-</td>
		<td>Scanned image extensions</td>
	</tr>
	<tr>
		<td><a name="AVE_EXTENSIONS_VIDEO"></a>AVE_EXTENSIONS_VIDEO</td>
		<td>String</td>
		<td>avi mp4 webm wmv mkv</td>
		<td>-</td>
		<td>Scanned video extensions</td>
	</tr>
	<tr>
		<td><a name="AVE_EXTENSIONS_AUDIO"></a>AVE_EXTENSIONS_AUDIO</td>
		<td>String</td>
		<td>mp3 ogg m4a wav aac opus m4a</td>
		<td>-</td>
		<td>Scanned audio extensions</td>
	</tr>
	<tr>
		<td><a name="AVE_EXTENSIONS_VIDEO_FOLLOW"></a>AVE_EXTENSIONS_VIDEO_FOLLOW</td>
		<td>String</td>
		<td>md5 sha256 crc32 whirlpool srt</td>
		<td>-</td>
		<td>Scanned additional extensions</td>
	</tr>
	<tr>
		<td><a name="AVE_IGNORE_VALIDATE_EXTENSIONS"></a>AVE_IGNORE_VALIDATE_EXTENSIONS</td>
		<td>String</td>
		<td>md5 sha256 crc32 whirlpool srt ave-guard ave-pat</td>
		<td>-</td>
		<td>Ignore extensions when process <a href="https://github.com/AbyssMorgan/AVE-PHP/wiki/FileFunctions#ValidateCheckSum">Validate CheckSum</a></td>
	</tr>
	<tr>
		<td><a name="AVE_EXTENSION_TO_LOWER"></a>AVE_EXTENSION_TO_LOWER</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_FILE_COUNT_FORMAT"></a>AVE_FILE_COUNT_FORMAT</td>
		<td>Enum</td>
		<td>ARGUMENTS</td>
		<td>ARGUMENTS / CSV</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_HASH_TO_UPPER"></a>AVE_HASH_TO_UPPER</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_LOAD_IDX_CHECKSUM"></a>AVE_LOAD_IDX_CHECKSUM</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_LOG_FOLDER"></a>AVE_LOG_FOLDER</td>
		<td>String</td>
		<td>%LOCALAPPDATA%\AVE\Logs</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_PART_SIZE"></a>AVE_PART_SIZE</td>
		<td>Integer</td>
		<td>250</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_PREFIX_PHOTO"></a>AVE_PREFIX_PHOTO</td>
		<td>String</td>
		<td>IMG</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_PREFIX_VIDEO"></a>AVE_PREFIX_VIDEO</td>
		<td>String</td>
		<td>VID</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_QUALITY_SUFFIX_HORIZONTAL"></a>AVE_QUALITY_SUFFIX_HORIZONTAL</td>
		<td>String</td>
		<td>p</td>
		<td>-</td>
		<td>Suffix added to folder name when use <a href="https://github.com/AbyssMorgan/AVE-PHP/wiki/FileNamesEditor#VideoGenerator">Generate video: CheckSum/Orientation/Thumbnail</a></td>
	</tr>
	<tr>
		<td><a name="AVE_QUALITY_SUFFIX_SQUARE"></a>AVE_QUALITY_SUFFIX_SQUARE</td>
		<td>String</td>
		<td>p</td>
		<td>-</td>
		<td>Suffix added to folder name when use <a href="https://github.com/AbyssMorgan/AVE-PHP/wiki/FileNamesEditor#VideoGenerator">Generate video: CheckSum/Orientation/Thumbnail</a></td>
	</tr>
	<tr>
		<td><a name="AVE_QUALITY_SUFFIX_VERTICAL"></a>AVE_QUALITY_SUFFIX_VERTICAL</td>
		<td>String</td>
		<td>p</td>
		<td>-</td>
		<td>Suffix added to folder name when use <a href="https://github.com/AbyssMorgan/AVE-PHP/wiki/FileNamesEditor#VideoGenerator">Generate video: CheckSum/Orientation/Thumbnail</a></td>
	</tr>
	<tr>
		<td><a name="AVE_THUMBNAIL_COLUMN"></a>AVE_THUMBNAIL_COLUMN</td>
		<td>Integer</td>
		<td>6</td>
		<td>-</td>
		<td>Determine number of thumbnail columns</td>
	</tr>
	<tr>
		<td><a name="AVE_THUMBNAIL_ROWS"></a>AVE_THUMBNAIL_ROWS</td>
		<td>Integer</td>
		<td>5</td>
		<td>-</td>
		<td>Determine number of thumbnail rows</td>
	</tr>
	<tr>
		<td><a name="AVE_THUMBNAIL_WIDTH"></a>AVE_THUMBNAIL_WIDTH</td>
		<td>Integer</td>
		<td>2048</td>
		<td>-</td>
		<td>Determine thumbnail total width</td>
	</tr>
	<tr>
		<td><a name="AVE_IGNORE_VALIDATE_FILES"></a>AVE_IGNORE_VALIDATE_FILES</td>
		<td>String</td>
		<td>desktop.ini</td>
		<td>desktop.ini;.htaccess</td>
		<td>Ignore file names when process <a href="https://github.com/AbyssMorgan/AVE-PHP/wiki/FileFunctions#ValidateCheckSum">Validate CheckSum</a></td>
	</tr>
	<tr>
		<td><a name="AVE_SUBTITLES_LANGUAGE"></a>AVE_SUBTITLES_LANGUAGE</td>
		<td>String</td>
		<td>PL</td>
		<td>-</td>
		<td>-</td>
	</tr>
	<tr>
		<td><a name="AVE_CHECK_FOR_UPDATES"></a>AVE_CHECK_FOR_UPDATES</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if check for updates when script init</td>
	</tr>
	<tr>
		<td><a name="AVE_CHECK_FOR_UPDATES_DAYS"></a>AVE_CHECK_FOR_UPDATES_DAYS</td>
		<td>Integer</td>
		<td>7</td>
		<td>-</td>
		<td>Determine every how many days to check for updates</td>
	</tr>
	<tr>
		<td><a name="AVE_LOG_EVENT"></a>AVE_LOG_EVENT</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if save event logs</td>
	</tr>
	<tr>
		<td><a name="AVE_LOG_ERROR"></a>AVE_LOG_ERROR</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if save error logs</td>
	</tr>
	<tr>
		<td><a name="AVE_SHOW_LOGO"></a>AVE_SHOW_LOGO</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if show logo</td>
	</tr>
	<tr>
		<td><a name="AVE_AVATAR_GENERATOR_VARIANTS"></a>AVE_AVATAR_GENERATOR_VARIANTS</td>
		<td>String</td>
		<td>1.0 1.5 1.75 2.0 2.5</td>
		<td>Float separated by a space</td>
		<td>Avatar generator distance variants</td>
	</tr>
	<tr>
		<td><a name="AVE_BACKUP_COMPRESS_LEVEL"></a>AVE_BACKUP_COMPRESS_LEVEL</td>
		<td>Integer</td>
		<td>5</td>
		<td>0 - 9</td>
		<td>Compression level</td>
	</tr>
	<tr>
		<td><a name="AVE_BACKUP_COMPRESS_TYPE"></a>AVE_BACKUP_COMPRESS_TYPE</td>
		<td>Enum</td>
		<td>7z</td>
		<td>7z / zip / bzip2 / gzip / tar / wim / xz</td>
		<td>Compression type</td>
	</tr>
	<tr>
		<td><a name="AVE_BACKUP_MAX_ALLOWED_PACKET"></a>AVE_BACKUP_MAX_ALLOWED_PACKET</td>
		<td>Integer</td>
		<td>536870912</td>
		<td>Bytes</td>
		<td>Value for SET GLOBAL `max_allowed_packet`</td>
	</tr>
	<tr>
		<td><a name="AVE_OPEN_LOG_EVENT"></a>AVE_OPEN_LOG_EVENT</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Specify whether the event log should be opened after the task is completed</td>
	</tr>
	<tr>
		<td><a name="AVE_CSV_SEPARATOR"></a>AVE_CSV_SEPARATOR</td>
		<td>String</td>
		<td>;</td>
		<td>-</td>
		<td>CSV Separator</td>
	</tr>
	<tr>
		<td><a name="AVE_COLOR"></a>AVE_COLOR</td>
		<td>String</td>
		<td>9F</td>
		<td>Windows CMD colors</td>
		<td>Sets the color of the console</td>
	</tr>
	<tr>
		<td><a name="AVE_WRITE_BUFFER_SIZE"></a>AVE_WRITE_BUFFER_SIZE</td>
		<td>String</td>
		<td>64 MB</td>
		<td>Integer + unit: B, KB, MB, GB, TB, PB, EB, ZB, YB</td>
		<td>Determine how much bytes will be buffered before write into file</td>
	</tr>
</table>
