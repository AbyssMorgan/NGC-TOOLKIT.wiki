# MySQL Tools Config File

For locate configuration file, run AVE-PHP and select tool 6.2, then edit \<label\>.ini

<table>
	<tr>
		<th>Key</th>
		<th>Type</th>
		<th>Default</th>
		<th>Available values</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a name="DB_HOST"></a>DB_HOST</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database host name</td>
	</tr>
	<tr>
		<td><a name="DB_PORT"></a>DB_PORT</td>
		<td>Integer</td>
		<td>-</td>
		<td>-</td>
		<td>Database port</td>
	</tr>
	<tr>
		<td><a name="DB_NAME"></a>DB_NAME</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database name</td>
	</tr>
	<tr>
		<td><a name="DB_USER"></a>DB_USER</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database user</td>
	</tr>
	<tr>
		<td><a name="DB_PASSWORD"></a>DB_PASSWORD</td>
		<td>String</td>
		<td>-</td>
		<td>-</td>
		<td>Database password</td>
	</tr>
	<tr>
		<td><a name="BACKUP_PATH"></a>BACKUP_PATH</td>
		<td>String</td>
		<td>-</td>
		<td>Valid folder path</td>
		<td>Backup location</td>
	</tr>
	<tr>
		<td><a name="BACKUP_COMPRESS"></a>BACKUP_COMPRESS</td>
		<td>Bool</td>
		<td>-</td>
		<td>true / false</td>
		<td>Determine if compress backup</td>
	</tr>
	<tr>
		<td><a name="BACKUP_TYPE_DATA"></a>BACKUP_TYPE_DATA</td>
		<td>Bool</td>
		<td>-</td>
		<td>true / false</td>
		<td>Determine if backup data from table</td>
	</tr>
	<tr>
		<td><a name="BACKUP_TYPE_STRUCTURE"></a>BACKUP_TYPE_STRUCTURE</td>
		<td>Bool</td>
		<td>-</td>
		<td>true / false</td>
		<td>Determine if backup structure from table</td>
	</tr>
	<tr>
		<td><a name="BACKUP_ADD_LABEL_TO_PATH"></a>BACKUP_ADD_LABEL_TO_PATH</td>
		<td>Bool</td>
		<td>true</td>
		<td>true / false</td>
		<td>Determine if label should be added to path</td>
	</tr>
	<tr>
		<td><a name="BACKUP_CURL_SEND_ERRORS"></a>BACKUP_CURL_SEND_ERRORS</td>
		<td>Bool</td>
		<td>false</td>
		<td>true / false</td>
		<td>Determine if curl callback can sent errors</td>
	</tr>
	<tr>
		<td><a name="BACKUP_CURL_CALLBACK"></a>BACKUP_CURL_CALLBACK</td>
		<td>String / Null</td>
		<td>null</td>
		<td>-</td>
		<td>Specify www url than be called when perform backup <a href="https://github.com/AbyssMorgan/AVE-PHP/wiki/MySQLToolsCurlCallback">more information</a></td>
	</tr>
	<tr>
		<td><a name="BACKUP_QUERY_LIMIT"></a>BACKUP_QUERY_LIMIT</td>
		<td>Integer</td>
		<td>50000</td>
		<td>-</td>
		<td>Determine how many records should be select at once</td>
	</tr>
	<tr>
		<td><a name="BACKUP_INSERT_LIMIT"></a>BACKUP_INSERT_LIMIT</td>
		<td>Integer</td>
		<td>100</td>
		<td>-</td>
		<td>Determine how many records should be added in a single insert</td>
	</tr>
	<tr>
		<td><a name="SAVE_RESULTS_SEPARATOR"></a>SAVE_RESULTS_SEPARATOR</td>
		<td>String</td>
		<td>|</td>
		<td>-</td>
		<td>Determine separator for columns when use MySQL Console</td>
	</tr>
	<tr>
		<td><a name="FOLDER_DATE_FORMAT"></a>FOLDER_DATE_FORMAT</td>
		<td>String</td>
		<td>Y-m-d_His</td>
		<td>-</td>
		<td>Determine backup folder date format</td>
	</tr>
	<tr>
		<td><a name="BACKUP_LOCK_TABLES"></a>BACKUP_LOCK_TABLES</td>
		<td>Bool</td>
		<td>false</td>
		<td>true / false</td>
		<td>Determine if lock tabled during backup</td>
	</tr>
</table>
