# API Endpoints
Data can be logged to the server via HTTP POST requests to the following API endpoints.
<table>
<tr>
<th>Sensor</th>
<th>Endpoint</th>
<th>Data to be sent (JSON array)</th>
</tr>
<tr>
<td>
Temperature
</td>
<td>
[URL]/api/temperature
</td>
<td>
location_id (int)
rainfall (float(2))
</td>
</tr>
<tr>
<td>
Moisture
</td>
<td>
[URL]/api/moisture
</td>
<td>
location_id (int)
moisture (tinyint(2))
</td>
</tr>
<tr>
<td>
Humidity
</td>
<td>
[URL]/api/humidity
</td>
<td>
location_id (int)
humidity (float(2))
</td>
</tr>
<tr>
<td>
pH
</td>
<td>
[URL]/api/acidity
</td>
<td>
location_id (int)
acidity (float(2))
</td>
</tr>
<tr>
<td>
Rainfall
</td>
<td>
[URL]/api/rain
</td>
<td>
location_id (int)
rainfall (float(2))
</td>
</tr>
<tr>
<td>
Battery Level
</td>
<td>
[URL]/api/battery
</td>
<td>
location_id (int)
rainfall (float(2))
</td>
</tr>
</table>