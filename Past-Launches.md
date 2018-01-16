Get latest launch
```http
GET https://api.spacexdata.com/v2/launches/latest
```
Get all past launches
```http
GET https://api.spacexdata.com/v2/launches
```
All past launches can be filtered though any combination of the following query strings

```http
GET https://api.spacexdata.com/v2/launches?launch_year=2017&rocket_id=falcon9&core_reuse=true&core_serial=B1029
```
Response
```json
[
    {
        "flight_number": 42,
        "launch_year": "2017",
        "launch_date_unix": 1498245000,
        "launch_date_utc": "2017-06-23T19:10:00Z",
        "launch_date_local": "2017-06-23T15:10:00-04:00",
        "rocket": {
            "rocket_id": "falcon9",
            "rocket_name": "Falcon 9",
            "rocket_type": "FT",
            "first_stage": {
                "cores": [
                    {
                        "core_serial": "B1029",
                        "reused": true,
                        "land_success": true,
                        "landing_type": "ASDS",
                        "landing_vehicle": "OCISLY"
                    }
                ]
            },
            "second_stage": {
                "payloads": [
                    {
                        "payload_id": "BulgariaSat-1",
                        "reused": false,
                        "customers": [
                            "Bulgaria Sat"
                        ],
                        "payload_type": "Satellite",
                        "payload_mass_kg": 3669,
                        "payload_mass_lbs": 8089,
                        "orbit": "GTO"
                    }
                ]
            }
        },
        "reuse": {
            "core": true,
            "side_core1": false,
            "side_core2": false,
            "fairings": false,
            "capsule": false
        },
        "telemetry": {
            "flight_club": "https://www.flightclub.io/results/?code=BGS1"
        },
        "launch_site": {
            "site_id": "ksc_lc_39a",
            "site_name": "KSC LC 39A",
            "site_name_long": "Kennedy Space Center Historic Launch Complex 39A"
        },
        "launch_success": true,
        "links": {
            "mission_patch": "http://i.imgur.com/VAvulaO.png",
            "reddit_campaign": "https://www.reddit.com/r/spacex/comments/69hhkm/bulgariasat1_launch_campaign_thread/",
            "reddit_launch": "https://www.reddit.com/r/spacex/comments/6isph2/welcome_to_the_rspacex_bulgariasat1_official/",
            "reddit_recovery": "https://www.reddit.com/r/spacex/comments/6k3kop/b10292_bulgariasat_1_recovery_thread/",
            "reddit_media": "https://www.reddit.com/r/spacex/comments/6iuj1z/rspacex_bulgariasat1_media_thread_videos_images/",
            "presskit": "http://www.spacex.com/sites/spacex/files/bulgariasat1presskit.pdf",
            "article_link": "https://en.wikipedia.org/wiki/BulgariaSat-1",
            "video_link": "https://www.youtube.com/watch?v=Y8mLi-rRTh8"
        },
        "details": "Second time a booster will be reused: Second flight of B1029 after the Iridium mission of January 2017. The satellite will be the first commercial Bulgarian-owned communications satellite and it will provide television broadcasts and other communications services over southeast Europe."
    }
]
```

####
####
####

| Query Stings  | Description |
| ------------- | ------------- |
| order  | Change result ordering by `asc` or `desc` |
| start & final  | Filter by a data range |
| flight\_number  | Filter by flight number  |
| launch\_year  | Filter by year  |
| launch\_date\_utc  | Filter by UTC timestamp  |
| launch\_date\_local  | Filter by local ISO timestamp  |
| rocket\_id  | Filter by rocket id  |
| rocket\_name  | Filter by rocket name  |
| rocket\_type  | Filter by rocket type  |
| core_serial  | Filter by core serial #  |
| cap_serial  | Filter by dragon capsule serial #  |
| core_reuse  | Filter by core reusability  |
| side\_core1_reuse  | Filter by Falcon Heavy side core 1 reuse  |
| side\_core2_reuse | Filter by Falcon Heavy side core 2 reuse  |
| fairings_reuse | Filter by fairing reuse  |
| capsule_reuse  | Filter by dragon capsule reuse  |
| site_id | Filter by launch site id  |
| site_name  | Filter by launch site name  |
| site\_name_long  | Filter by long launch site name  |
| payload_id  | Filter by payload id  |
| customer | Filter by launch customer  |
| payload_type  | Filter by payload type  |
| orbit  | Filter by payload orbit  |
| launch_success  | Filter by successful launches  |
| reused  | Filter by launches with reused cores  |
| land_success  | Filter by sucessful core landings  |
| landing_type  | Filter by landing method  |
| landing_vehicle  | Filter by landing vehicle  |