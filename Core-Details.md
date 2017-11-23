Get detailed info on all cores
```http
GET https://api.spacexdata.com/v2/parts/cores
```

Filter cores by using any combination of these querystrings
```http
GET https://api.spacexdata.com/v2/parts/cores?core_serial=B1041
```
Response
```json
[
    {
        "core_serial": "B1041",
        "status": "active",
        "original_launch": "2017-10-09T12:37:00Z",
        "missions": [
            "Iridium NEXT 21-30"
        ],
        "rtls_attempt": false,
        "rtls_landings": 0,
        "asds_attempt": true,
        "asds_landings": 1,
        "water_landing": false,
        "details": "In refurbishment"
    }
]
```

| Query Stings  | Description |
| ------------- | ------------- |
| core_serial  | Filter by core serial # |
| status  | Filter by flight status  |
| original_launch  | Filter by original launch date  |
| missions  | Filter by flight missions  |
| rtls_attempt  | Filter by at least 1 rtls attempt  |
| rtls_landings  | Filter by total number of landings  |
| asds_attempt  | Filter by at least 1 asds attempt  |
| asds_landings  | Filter by total number of landings |
| water_landing  | Filter by at least 1 water landing  |