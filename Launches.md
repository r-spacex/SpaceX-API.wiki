## Examples
Get latest launch
```http
GET https://api.spacexdata.com/v2/launches/latest
```

Get next launch
```http
GET https://api.spacexdata.com/v2/launches/next
```

Get all past launches
```http
GET https://api.spacexdata.com/v2/launches
```

Get all upcoming launches
```http
GET https://api.spacexdata.com/v2/launches/upcoming
```

Get all upcoming and past launches
```http
GET https://api.spacexdata.com/v2/launches/all
```

All launches can be filtered though any combination of the following query strings

```http
GET https://api.spacexdata.com/v2/launches?launch_year=2017&rocket_id=falcon9&core_reuse=true&core_serial=B1029
```

## Querystring Response Notes
* By default, the `launches` endpoint returns an array of JSON objects when queried
* `launches/next` and `launches/latest` returns one object instead of an array, since only one launch is possible for those endpoints
* If no match is found when using querystring filtering, an empty array is returned `[]` with a 200 response code

## Query String Options
| Query Strings  | Description |
| ------------- | ------------- |
| id  | Set as `true` to show mongo document id's |
| flight\_id  | Filter launches by mongo document id |
| order  | Change result ordering by setting values of `asc` or `desc` |
| start & end  | Include both to sort by date range using any valid javascript date format |
| flight\_number  | Filter by flight number  |
| launch\_year  | Filter by year  |
| launch\_date\_utc  | Filter by UTC timestamp  |
| launch\_date\_local  | Filter by local ISO timestamp  |
| rocket\_id  | Filter by rocket id  |
| rocket\_name  | Filter by rocket name  |
| rocket\_type  | Filter by rocket type  |
| core_serial  | Filter by core serial #  |
| cap_serial  | Filter by dragon capsule serial #  |
| core_flight  | Filter by core flight number  |
| block  | Filter by core block number  |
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

## HTTP Response Codes
| Code  | Description |
| ------------- | ------------- |
| 200  | Returns all launches by default |
| 404  | Returns  `Not Found` |

## Sample Response
```json
{
  "flight_number": 60,
  "mission_name": "TESS",
  "launch_year": "2018",
  "launch_date_unix": 1524091860,
  "launch_date_utc": "2018-04-18T22:51:00.000Z",
  "launch_date_local": "2018-04-18T18:51:00-04:00",
  "rocket": {
    "rocket_id": "falcon9",
    "rocket_name": "Falcon 9",
    "rocket_type": "FT",
    "first_stage": {
      "cores": [
        {
          "core_serial": "B1045",
          "flight": 1,
          "block": 4,
          "reused": false,
          "land_success": true,
          "landing_type": "ASDS",
          "landing_vehicle": "OCISLY"
        }
      ]
    },
    "second_stage": {
      "block": 4,
      "payloads": [
        {
          "payload_id": "TESS",
          "reused": false,
          "customers": [
            "NASA"
          ],
          "payload_type": "Satellite",
          "payload_mass_kg": 350,
          "payload_mass_lbs": 772,
          "orbit": "HEO",
          "orbit_params": {
            "reference_system": "highly-elliptical",
            "regime": "high-earth",
            "longitude": null,
            "semi_major_axis_km": 240000,
            "eccentricity": 0.55,
            "periapsis_km": 108000,
            "apoapsis_km": 375000,
            "inclination_deg": 37,
            "period_min": 19728,
            "lifespan_years": 10
          }
        }
      ]
    }
  },
  "telemetry": {
    "flight_club": "https://www.flightclub.io/results/?code=TESS"
  },
  "reuse": {
    "core": true,
    "side_core1": false,
    "side_core2": false,
    "fairings": false,
    "capsule": false
  },
  "launch_site": {
    "site_id": "ccafs_slc_40",
    "site_name": "CCAFS SLC 40",
    "site_name_long": "Cape Canaveral Air Force Station Space Launch Complex 40"
  },
  "launch_success": true,
  "links": {
    "mission_patch": "https://images2.imgbox.com/7d/2c/pYXpOVCz_o.png",
    "mission_patch_small": "https://images2.imgbox.com/ca/54/EEGqRRto_o.png",
    "reddit_campaign": "https://www.reddit.com/r/spacex/comments/88l46q/tess_launch_campaign_thread/",
    "reddit_launch": "https://www.reddit.com/r/spacex/comments/8cm61o/rspacex_tess_official_launch_discussion_updates/",
    "reddit_recovery": null,
    "reddit_media": "https://www.reddit.com/r/spacex/comments/8cmzop/rspacex_tess_media_thread_videos_images_gifs/",
    "presskit": "http://www.spacex.com/sites/spacex/files/tesspresskitfinal417.pdf",
    "article_link": "https://spaceflightnow.com/2018/04/19/all-sky-surveyor-launched-from-cape-canaveral-on-the-hunt-for-exoplanets/",
    "wikipedia": "https://en.wikipedia.org/wiki/Transiting_Exoplanet_Survey_Satellite",
    "video_link": "https://www.youtube.com/watch?v=aY-0uBIYYKk"
  },
  "details": "Part of the Explorers program, this space telescope is intended for wide-field search of exoplanets transiting nearby stars. It is the first NASA high priority science mission launched by SpaceX. It was the first time SpaceX launched a scientific satellite not primarily intended for Earth observations. The second stage placed it into a high-Earth elliptical orbit, after which the satellite's own booster will perform complex maneuvers including a lunar flyby, and over the course of two months, reach a stable, 2:1 resonant orbit with the Moon. In January 2018, SpaceX received NASA's Launch Services Program Category 2 certification of its Falcon 9 'Full Thrust', certification which is required for launching medium risk missions like TESS. It was the last launch of a new Block 4 booster, and marked the 24th successful recovery of the booster. An experimental water landing was performed in order to attempt fairing recovery."
}
```

## Return Values
| Field Name  | Data Type | Sample Value |
| ------------- | ------------- | ------------- |
| flight\_number  | Number | 28
| launch\_year  | String | "2018"
| launch\_date\_unix  | Number | 1522419231
| launch\_date\_utc  | ISO 8601 String | "2018-03-30T14:13:51Z"
| launch\_date\_local  | ISO 8601 String | "2018-03-30T07:13:51-08:00"
| rocket\_id  | String | "falcon9"
| rocket\_name  | String | "Falcon 9"
| rocket\_type  | String | "FT"
| core\_serial  | String | "B1041"
| flight  | Number | 2
| block  | Number | 4
| reused  | Boolean | true
| land\_success  | Boolean | true
| landing\_type  | String | "ASDS"
| landing\_vehicle  | String | "OCISLY"
| payload\_id  | String | "Iridium NEXT 5"
| reused  | Boolean | true
| customers  | String Array | "Iridium Communications"
| payload\_type  | String | "Satellite"
| payload\_mass\_kg  | Number | 9600
| payload\_mass\_lbs  | Number | 12000
| orbit  | String | "LEO"
| reference_system  | String | "geostationary"
| regime  | String | "geocentric"
| longitude  | Number | 154.0
| semi_major_axis_km  | Number | 240000.0
| eccentricity  | Number | 0.0001744
| periapsis_km  | Number | 35779.0
| apoapsis_km  | Number | 35794.0
| inclination_deg  | Number | 37.0
| period_min  | Number | 101.0
| lifespan_years  | Number | 15
| flight\_club | String | "https://www.flightclub.io/results/?code=IRD5"
| core | Boolean | true
| side\_core1 | Boolean | true
| side\_core2 | Boolean | true
| fairings | Boolean | true
| capsule | Boolean | true
| site\_id  | String | "vafb_slc_4e"
| site\_name  | String | "VAFB SLC 4E"
| site\_name\_long  | String | "Vandenberg Air Force Base Space Launch Complex 4E"
| launch\_success  | Boolean | true
| mission\_patch  | String | "https://i.imgur.com/QUSoLHy.png"
| reddit\_campaign  | String | "https://www.reddit.com/r/spacex/comments/82njj5/iridium_next_constellation_mission_5_launch/"
| reddit\_launch  | String | "https://www.reddit.com/r/spacex/comments/88184i/rspacex_iridium_next_5_official_launch_discussion/"
| reddit\_recovery  | String | null
| reddit\_media  | String | "https://www.reddit.com/r/spacex/comments/88114l/rspacex_iridium5_media_thread_videos_images_gifs/"
| presskit  | String | "http://www.spacex.com/sites/spacex/files/iridium-5_press_kit.pdf"
| article\_link  | String | "https://spaceflightnow.com/2018/03/30/iridium-messaging-network-gets-another-boost-from-spacex/"
| video\_link  | String | "https://www.youtube.com/watch?v=mp0TW8vkCLg"
| details  | String | "Placeholder text"