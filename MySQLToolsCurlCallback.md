# MySQL Tools Curl Callback

Curl callback is www url than be called when perform mysql backup.
When backup perform, AVE-PHP will be call url in GET method.

- Example json:
```
{"maintenance":true,"state":"BACKUP_START"}
```

# State list

<table>
	<tr>
		<th>Keyword</th>
		<th>Maintenance</th>
		<th>Additional fields</th>
		<th>Description</th>
	</tr>
	<tr>
		<td><a name="BACKUP_START"></a>BACKUP_START</td>
		<td>true</td>
		<td>-</td>
		<td>Called when backup start</td>
	</tr>
	<tr>
		<td><a name="BACKUP_END"></a>BACKUP_END</td>
		<td>false</td>
		<td>-</td>
		<td>Called when backup end</td>
	</tr>
	<tr>
		<td><a name="BACKUP_TABLE_START"></a>BACKUP_TABLE_START</td>
		<td>true</td>
		<td>table</td>
		<td>Called when table backup start</td>
	</tr>
	<tr>
		<td><a name="BACKUP_TABLE_END"></a>BACKUP_TABLE_END</td>
		<td>true</td>
		<td>table</td>
		<td>Called when table backup end without errors</td>
	</tr>
	<tr>
		<td><a name="BACKUP_TABLE_ERROR"></a>BACKUP_TABLE_ERROR</td>
		<td>true</td>
		<td>table, errors</td>
		<td>Called when table backup skipped due to errors</td>
	</tr>
	<tr>
		<td><a name="COMPRESS_BACKUP_START"></a>COMPRESS_BACKUP_START</td>
		<td>false</td>
		<td>-</td>
		<td>Called when backup compress start</td>
	</tr>
	<tr>
		<td><a name="COMPRESS_BACKUP_END"></a>COMPRESS_BACKUP_END</td>
		<td>false</td>
		<td>-</td>
		<td>Called when backup compress end without errors</td>
	</tr>
	<tr>
		<td><a name="COMPRESS_BACKUP_ERROR"></a>COMPRESS_BACKUP_ERROR</td>
		<td>false</td>
		<td>-</td>
		<td>Called when backup compress end with errors</td>
	</tr>
</table>
