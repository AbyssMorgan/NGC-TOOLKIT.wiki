# MySQL Tools Config File

For locate configuration file, run NGC-TOOLKIT and select tool 6 2, then edit \<label\>.ini

<table>
	<tr>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Available values</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a id="DB_HOST"></a>DB_HOST</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database host name</td>
	</tr>
	<tr>
		<td><a id="DB_PORT"></a>DB_PORT</td>
		<td>Integer</td>
		<td>-</td>
		<td>-</td>
		<td>Database port</td>
	</tr>
	<tr>
		<td><a id="DB_NAME"></a>DB_NAME</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database name</td>
	</tr>
	<tr>
		<td><a id="DB_USER"></a>DB_USER</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database user</td>
	</tr>
	<tr>
		<td><a id="DB_PASSWORD"></a>DB_PASSWORD</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database password</td>
	</tr>
	<tr>
		<td><a id="DB_SSL"></a>DB_SSL</td>
		<td>Boolean</td>
		<td>false</td>
		<td>true / false</td>
		<td>Enables or disables SSL/TLS encryption for the MySQL connection</td>
	</tr>
	<tr>
		<td><a id="DB_SSL_CA"></a>DB_SSL_CA</td>
		<td>String / Null</td>
		<td>null</td>
		<td>Path to CA file or null</td>
		<td>Path to Certificate Authority (CA) file used to verify the MySQL server certificate</td>
	</tr>
	<tr>
		<td><a id="DB_SSL_CERT"></a>DB_SSL_CERT</td>
		<td>String / Null</td>
		<td>null</td>
		<td>Path to client certificate file or null</td>
		<td>Path to client SSL certificate used for authentication</td>
	</tr>
	<tr>
		<td><a id="DB_SSL_KEY"></a>DB_SSL_KEY</td>
		<td>String / Null</td>
		<td>null</td>
		<td>Path to client private key file or null</td>
		<td>Path to client private key associated with the SSL certificate</td>
	</tr>
	<tr>
		<td><a id="BACKUP_PATH"></a>BACKUP_PATH</td>
		<td>String</td>
		<td>-</td>
		<td>Valid folder path</td>
		<td>Backup location</td>
	</tr>
	<tr>
		<td><a id="BACKUP_COMPRESS"></a>BACKUP_COMPRESS</td>
		<td>Bool</td>
		<td>-</td>
		<td>true / false</td>
		<td>Determine if compress backup</td>
	</tr>
	<tr>
		<td><a id="BACKUP_TYPE_DATA"></a>BACKUP_TYPE_DATA</td>
		<td>Bool</td>
		<td>-</td>
		<td>true / false</td>
		<td>Determine if backup data from table</td>
	</tr>
	<tr>
		<td><a id="BACKUP_TYPE_STRUCTURE"></a>BACKUP_TYPE_STRUCTURE</td>
		<td>Bool</td>
		<td>-</td>
		<td>true / false</td>
		<td>Determine if backup structure from table</td>
	</tr>
	<tr>
		<td><a id="BACKUP_ADD_LABEL_TO_PATH"></a>BACKUP_ADD_LABEL_TO_PATH</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if label should be added to path</td>
	</tr>
	<tr>
		<td><a id="BACKUP_CURL_SEND_ERRORS"></a>BACKUP_CURL_SEND_ERRORS</td>
		<td>Bool</td>
		<td>false</td>
		<td>true / false</td>
		<td>Determine if curl callback can sent errors</td>
	</tr>
	<tr>
		<td><a id="BACKUP_CURL_CALLBACK"></a>BACKUP_CURL_CALLBACK</td>
		<td>String / Null</td>
		<td>null</td>
		<td>-</td>
		<td>Specify www url than be called when perform backup <a href="MySQLToolsCurlCallback">more information</a></td>
	</tr>
	<tr>
		<td><a id="BACKUP_CURL_HTTP_VERSION"></a>BACKUP_CURL_HTTP_VERSION</td>
		<td>Int</td>
		<td>2</td>
		<td>Curl Http Version</td>
		<td>Determine http version for requests</td>
	</tr>
	<tr>
		<td><a id="BACKUP_QUERY_LIMIT"></a>BACKUP_QUERY_LIMIT</td>
		<td>Integer</td>
		<td>50000</td>
		<td>-</td>
		<td>Determine how many records should be select at once</td>
	</tr>
	<tr>
		<td><a id="BACKUP_INSERT_LIMIT"></a>BACKUP_INSERT_LIMIT</td>
		<td>Integer</td>
		<td>100</td>
		<td>-</td>
		<td>Determine how many records should be added in a single insert</td>
	</tr>
	<tr>
		<td><a id="BACKUP_LOCK_TABLES"></a>BACKUP_LOCK_TABLES</td>
		<td>Bool</td>
		<td>false</td>
		<td>true / false</td>
		<td>Determine if lock tabled during backup</td>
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
		<td>8 - 273</td>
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
		<td>1 - number of CPU threads</td>
		<td>Maximum number of CPU threads used for compression</td>
	</tr>
	<tr>
		<td><a id="SAVE_RESULTS_SEPARATOR"></a>SAVE_RESULTS_SEPARATOR</td>
		<td>String</td>
		<td>|</td>
		<td>-</td>
		<td>Determine separator for columns when use MySQL Console</td>
	</tr>
	<tr>
		<td><a id="FOLDER_DATE_FORMAT"></a>FOLDER_DATE_FORMAT</td>
		<td>String</td>
		<td>Y-m-d_His</td>
		<td>-</td>
		<td>Determine backup folder date format</td>
	</tr>
</table>
