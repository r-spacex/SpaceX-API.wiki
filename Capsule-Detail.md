Get detailed info on all capsules
```http
GET https://api.spacexdata.com/v2/parts/caps
```
Filter all capsules by using any combination of these querystrings
```http
GET https://api.spacexdata.com/v2/parts/caps?capsule_serial=C113
```
Response
```json
[
    {
        "capsule_serial": "C113",
        "status": "active",
        "original_launch": "2017-08-14T16:31:00Z",
        "missions": [
            "SpaceX CRS-12"
        ],
        "landings": 1,
        "type": "Dragon 1.1",
        "details": ""
    }
]
```

| Query Stings  | Description |
| ------------- | ------------- |
| capsule_serial  | Filter by capsule serial # |
| status  | Filter by capsule status  |
| original_launch  | Filter by original launch date  |
| missions  | Filter by flight missions  |
| landings  | Filter by # of landings  |
| type  | Filter by type of dragon capusle  |