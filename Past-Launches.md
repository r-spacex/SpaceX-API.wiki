Get latest launch
```http
GET https://api.spacexdata.com/v2/launches/latest
```
Get all past launches
```http
GET https://api.spacexdata.com/v2/launches
```
All past launches can be filtered though any conbination of the following querystrings

```http
GET https://api.spacexdata.com/v2/launches?launch_year=2017&rocket_id=falcon9&core_reuse=true&orbit=LEO
```

| Query Stings  | Description | Sample Input |
| ------------- | ------------- | ------------- |
| start & final  | Filter by a data range | start=2015-09-21&final=2017-05-11  |
| flight\_number  | Filter by flight number  | flight\_number=48  |
| launch\_year  | Filter by year  | launch_year=2017  |
| launch\_date\_utc  | Filter by UTC timestamp  | launch\_date_utc=2017-10-09T12:37:00Z  |
| launch\_date\_local  | Filter by local ISO timestamp  | launch\_date\_local=2017-10-09T05:37:00-07:00  |
| rocket\_id  | Filter by rocket id  | rocket_id=falcon9  |
| rocket\_name  | Filter by rocket name  | rocket_name=Falcon+9  |
| rocket\_type  | Filter by rocket type  | rocket_type=FT  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |