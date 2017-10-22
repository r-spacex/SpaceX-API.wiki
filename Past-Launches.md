Get all past launches
```http
GET https://api.spacexdata.com/v1/launches
```
Get latest launch
```http
GET https://api.spacexdata.com/v1/launches/latest
```
Get past launches by launch site
```http
GET https://api.spacexdata.com/v1/launches?site=vafb_slc_4e
```
Get past launches with ASDS landings
```http
GET https://api.spacexdata.com/v1/launches/asds
```
Get past launches with RTLS landings
```http
GET https://api.spacexdata.com/v1/launches/rtls
```
Get past launches by year
```http
GET https://api.spacexdata.com/v1/launches?year=2017
```
Get past launches in a date range
```http
GET https://api.spacexdata.com/v1/launches?start=2011-01-20&final=2017-05-25
```