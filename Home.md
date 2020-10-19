Welcome to the stacja-meteo wiki!


## Model
Please find the model below:

![model_img](https://github.com/kboroszko/stacja-meteo/blob/master/doc/stacja_meteo_model.png)

## API

The api part of the app is devoted to creating endpoints for geting and posting the data.

There are three endpoints:

### 1. GET STATIONS
```
/api/stations
```
returns a json with station names mapped to ids like so:
```
{
  "Warszawa": 1,
  "Krakow": 2,
  "Gdansk": 3,
}
```

### 2. GET DATA
```
/api/<station_id>/get_data
```
where station_id is the aforementioned station ID
there are also arguments passed: ```from``` and ``to`` timestamps to define the requested time period, ```data_type``` type of the requested data.

### 3. POST DATA
```
/api/<station_id>/post_data
```
and the data is passed in json 
with data_type as key
like so:
```
{
  "timestamp": "2018-12-25 09:27:53",
  "PRESSURE": 1234.567,
  "TEMPERATURE": 12.34,
}
```

## PORTAL

The portal is used to view the collected data.