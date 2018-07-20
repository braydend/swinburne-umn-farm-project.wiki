# API Endpoints
Data can be logged to the server via HTTP POST requests to the following API endpoints.
<table>
<tr>
<th>Sensor</th>
</tr>
</table>
**Temperature**
[URL]/api/temperature
location_id (int)
rainfall (float(2))

**Moisture**
[URL]/api/moisture
location_id (int)
moisture (tinyint(2))

**Humidity**
[URL]/api/humidity
location_id (int)
humidity (float(2))

**pH**
[URL]/api/acidity
location_id (int)
acidity (float(2))

**Rainfall**
[URL]/api/rain
location_id (int)
rainfall (float(2))

**Battery Level**
[URL]/api/battery
location_id (int)
rainfall (float(2))
