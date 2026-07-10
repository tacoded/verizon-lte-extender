# Verizon LTE Network Extender

ASK-SFE116

![Extender](lte-extender.jpg)

[Authentication](https://github.com/bditter/ha-verizon-lte-extender/blob/main/README.md#authentication)

# endpoints
```
/webapi/gps
/webapi/devices
/webapi/performance
/webapi/simStatus
/webapi/info
```

# /webapi/gps

```
{
    "gps": {
        "result": 1,
        "message": "",
        "currentTime": "07-10-2026 12:46:32 EDT",
        "lati": "49.112528",
        "longi": "-74.871969",
        "gpsSignal": 1,
        "gpsStatus": "Location Acquired",
        "gpsAmount": 8,
        "gpsAmountTot": 11,
        "GpsList": [
            {
                "SatelliteId": 15,
                "SatelliteQual": "24.8"
            },
            {
                "SatelliteId": 11,
                "SatelliteQual": "23.9"
            },
            {
                "SatelliteId": 29,
                "SatelliteQual": "23.3"
            },
            {
                "SatelliteId": 5,
                "SatelliteQual": "21.0"
            },
            {
                "SatelliteId": 20,
                "SatelliteQual": "20.6"
            },
            {
                "SatelliteId": 21,
                "SatelliteQual": "15.1"
            },
            {
                "SatelliteId": 24,
                "SatelliteQual": "14.8"
            },
            {
                "SatelliteId": 23,
                "SatelliteQual": "14.5"
            }
        ],
        "HourlySatelliteSignals": [
            {
                "date": "2026-07-09 13:00:00 EDT",
                "Max": "9",
                "Min": "3",
                "Avg": "6.2"
            },
            {
                "date": "2026-07-09 14:00:00 EDT",
                "Max": "8",
                "Min": "3",
                "Avg": "5.9"
            },
            {
                "date": "2026-07-09 15:00:00 EDT",
                "Max": "9",
                "Min": "3",
                "Avg": "6.3"
            },
            {
                "date": "2026-07-09 16:00:00 EDT",
                "Max": "8",
                "Min": "3",
                "Avg": "5.5"
            },
            {
                "date": "2026-07-09 17:00:00 EDT",
                "Max": "10",
                "Min": "4",
                "Avg": "6.8"
            },
            {
                "date": "2026-07-09 18:00:00 EDT",
                "Max": "10",
                "Min": "6",
                "Avg": "7.7"
            },
            {
                "date": "2026-07-09 19:00:00 EDT",
                "Max": "10",
                "Min": "5",
                "Avg": "7.9"
            },
            {
                "date": "2026-07-09 20:00:00 EDT",
                "Max": "9",
                "Min": "4",
                "Avg": "6.9"
            },
            {
                "date": "2026-07-09 21:00:00 EDT",
                "Max": "10",
                "Min": "4",
                "Avg": "6.6"
            },
            {
                "date": "2026-07-09 22:00:00 EDT",
                "Max": "10",
                "Min": "4",
                "Avg": "7.1"
            },
            {
                "date": "2026-07-09 23:00:00 EDT",
                "Max": "9",
                "Min": "3",
                "Avg": "6.3"
            },
            {
                "date": "2026-07-10 00:00:00 EDT",
                "Max": "8",
                "Min": "4",
                "Avg": "6.8"
            },
            {
                "date": "2026-07-10 01:00:00 EDT",
                "Max": "8",
                "Min": "3",
                "Avg": "6.3"
            },
            {
                "date": "2026-07-10 02:00:00 EDT",
                "Max": "10",
                "Min": "5",
                "Avg": "7.5"
            },
            {
                "date": "2026-07-10 03:00:00 EDT",
                "Max": "10",
                "Min": "4",
                "Avg": "7.5"
            },
            {
                "date": "2026-07-10 04:00:00 EDT",
                "Max": "10",
                "Min": "5",
                "Avg": "7.3"
            },
            {
                "date": "2026-07-10 05:00:00 EDT",
                "Max": "10",
                "Min": "3",
                "Avg": "7.6"
            },
            {
                "date": "2026-07-10 06:00:00 EDT",
                "Max": "10",
                "Min": "3",
                "Avg": "6.9"
            },
            {
                "date": "2026-07-10 07:00:00 EDT",
                "Max": "10",
                "Min": "3",
                "Avg": "6.5"
            },
            {
                "date": "2026-07-10 08:00:00 EDT",
                "Max": "10",
                "Min": "4",
                "Avg": "7.2"
            },
            {
                "date": "2026-07-10 09:00:00 EDT",
                "Max": "11",
                "Min": "5",
                "Avg": "8.2"
            },
            {
                "date": "2026-07-10 10:00:00 EDT",
                "Max": "10",
                "Min": "5",
                "Avg": "7.9"
            },
            {
                "date": "2026-07-10 11:00:00 EDT",
                "Max": "10",
                "Min": "5",
                "Avg": "7.7"
            },
            {
                "date": "2026-07-10 12:00:00 EDT",
                "Max": "9",
                "Min": "4",
                "Avg": "6.7"
            }
        ],
        "HourlySatelliteQualities": [
            {
                "date": "2026-07-09 13:00:00 EDT",
                "Max": "30.8",
                "Min": "11.0",
                "Avg": "18.5"
            },
            {
                "date": "2026-07-09 14:00:00 EDT",
                "Max": "30.3",
                "Min": "10.7",
                "Avg": "18.6"
            },
            {
                "date": "2026-07-09 15:00:00 EDT",
                "Max": "28.8",
                "Min": "10.1",
                "Avg": "18.3"
            },
            {
                "date": "2026-07-09 16:00:00 EDT",
                "Max": "30.6",
                "Min": "10.5",
                "Avg": "18.1"
            },
            {
                "date": "2026-07-09 17:00:00 EDT",
                "Max": "32.6",
                "Min": "10.5",
                "Avg": "19.0"
            },
            {
                "date": "2026-07-09 18:00:00 EDT",
                "Max": "32.4",
                "Min": "8.0",
                "Avg": "20.1"
            },
            {
                "date": "2026-07-09 19:00:00 EDT",
                "Max": "31.2",
                "Min": "8.0",
                "Avg": "20.1"
            },
            {
                "date": "2026-07-09 20:00:00 EDT",
                "Max": "33.5",
                "Min": "10.9",
                "Avg": "19.6"
            },
            {
                "date": "2026-07-09 21:00:00 EDT",
                "Max": "33.5",
                "Min": "10.6",
                "Avg": "20.0"
            },
            {
                "date": "2026-07-09 22:00:00 EDT",
                "Max": "32.8",
                "Min": "7.7",
                "Avg": "19.4"
            },
            {
                "date": "2026-07-09 23:00:00 EDT",
                "Max": "30.9",
                "Min": "10.6",
                "Avg": "19.5"
            },
            {
                "date": "2026-07-10 00:00:00 EDT",
                "Max": "31.6",
                "Min": "9.6",
                "Avg": "19.5"
            },
            {
                "date": "2026-07-10 01:00:00 EDT",
                "Max": "33.9",
                "Min": "9.0",
                "Avg": "20.0"
            },
            {
                "date": "2026-07-10 02:00:00 EDT",
                "Max": "31.5",
                "Min": "10.5",
                "Avg": "19.6"
            },
            {
                "date": "2026-07-10 03:00:00 EDT",
                "Max": "31.3",
                "Min": "9.2",
                "Avg": "19.5"
            },
            {
                "date": "2026-07-10 04:00:00 EDT",
                "Max": "33.5",
                "Min": "10.5",
                "Avg": "19.2"
            },
            {
                "date": "2026-07-10 05:00:00 EDT",
                "Max": "30.7",
                "Min": "10.5",
                "Avg": "19.4"
            },
            {
                "date": "2026-07-10 06:00:00 EDT",
                "Max": "32.1",
                "Min": "10.7",
                "Avg": "18.7"
            },
            {
                "date": "2026-07-10 07:00:00 EDT",
                "Max": "33.1",
                "Min": "10.7",
                "Avg": "19.0"
            },
            {
                "date": "2026-07-10 08:00:00 EDT",
                "Max": "30.2",
                "Min": "10.5",
                "Avg": "19.6"
            },
            {
                "date": "2026-07-10 09:00:00 EDT",
                "Max": "34.5",
                "Min": "9.9",
                "Avg": "20.0"
            },
            {
                "date": "2026-07-10 10:00:00 EDT",
                "Max": "32.7",
                "Min": "11.1",
                "Avg": "19.8"
            },
            {
                "date": "2026-07-10 11:00:00 EDT",
                "Max": "28.7",
                "Min": "10.9",
                "Avg": "19.2"
            },
            {
                "date": "2026-07-10 12:00:00 EDT",
                "Max": "29.4",
                "Min": "8.8",
                "Avg": "18.5"
            }
        ]
    },
```
# /webapi/devices

```
    "devices": {
        "result": 1,
        "message": "",
        "currentTime": "07-10-2026 12:46:33 EDT",
        "activeUECount": 0,
        "activeUECountMem": 0,
        "activeUECountTot": 0,
        "emerAcUECount": 0,
        "emerAcUECountMem": 0,
        "emerAcUECountTot": 0,
        "operationModeLastHour": "1",
        "peakConnectedUsersLastHourEventTime": "07-10-2026 12:00:00 EDT",
        "peakConnectedUsersLastHour": 3,
        "peakConnectedUsersLastHourMem": 0,
        "peakConnectedUsersLastHourTot": 3,
        "peakCapacityUsedLastHour": "21.43",
        "peakCapacityUsedLastHourMem": "0.00",
        "peakCapacityUsedLastHourTot": "21.43",
        "operationModeLast24Hours": "2",
        "peakConnectedUsersLast24HoursEventTime": "07-10-2026 12:00:00 EDT",
        "peakConnectedUsersLast24Hours": 3,
        "peakConnectedUsersLast24HoursMem": 0,
        "peakConnectedUsersLast24HoursTot": 3,
        "peakCapacityUsedLast24Hours": "21.43",
        "peakCapacityUsedLast24HoursMem": "0.00",
        "peakCapacityUsedLast24HoursTot": "21.43",
        "HourlyCapacityUsed": [
            {
                "time": "20260710T030000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "0.00",
                "total": "0.00"
            },
            {
                "time": "20260710T040000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "0.00",
                "total": "0.00"
            },
            {
                "time": "20260710T050000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "0.00",
                "total": "0.00"
            },
            {
                "time": "20260710T060000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "0.00",
                "total": "0.00"
            },
            {
                "time": "20260710T070000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "0.00",
                "total": "0.00"
            },
            {
                "time": "20260710T080000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "0.00",
                "total": "0.00"
            },
            {
                "time": "20260710T090000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "14.29",
                "total": "14.29"
            },
            {
                "time": "20260710T100000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "7.14",
                "total": "7.14"
            },
            {
                "time": "20260710T110000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "14.29",
                "total": "14.29"
            },
            {
                "time": "20260710T120000 EDT",
                "operationMode": "open",
                "member": "0.00",
                "nonMember": "21.43",
                "total": "21.43"
            }
        ]
    },
```
# /webapi/performance

```
    "performance": {
        "result": 1,
        "message": "",
        "currentTime": "07-10-2026 12:46:34 EDT",
        "CurrentBandWidth": [
            {
                "date": "2026-07-10 12:30:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:30:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:30:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:31:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:31:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:31:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:31:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:31:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:31:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:32:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:32:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:32:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:32:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:32:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:32:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:33:00 EDT",
                "Downlink": "0.1",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:33:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:33:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:33:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:33:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:33:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:34:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:34:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:34:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:34:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:34:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:34:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:35:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:35:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:35:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:35:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:35:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:35:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:36:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:36:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:36:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:36:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:36:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:36:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:37:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:37:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:37:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:37:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:37:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:37:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:38:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:38:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:38:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:38:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:38:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:38:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:39:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:39:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:39:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:39:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:39:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:39:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:40:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:40:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:40:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:40:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:40:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:40:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:41:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:41:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:41:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:41:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:41:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:41:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:42:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:42:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:42:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:42:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:42:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:42:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:43:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:43:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:43:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:43:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:43:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:43:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:44:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:44:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:44:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:44:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:44:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:44:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:45:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:45:10 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:45:20 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:45:30 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:45:40 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:45:50 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            }
        ],
        "HourlyBandWidth": [
            {
                "date": "2026-07-10 05:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 06:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 07:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 08:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 09:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 10:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 11:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            },
            {
                "date": "2026-07-10 12:00:00 EDT",
                "Downlink": "0.0",
                "Uplink": "0.0"
            }
        ]
    },
```
# /webapi/simStatus

```
    "simStatus": {
        "result": 1,
        "message": "",
        "FourGsignal": 1,
        "cellType": 1,
        "gpsSignal": 1,
        "operationMode": "Open",
        "csgID": "Will display the data after login",
        "hnbName": "Will display the data after login",
        "mdn": "Will display the data after login",
        "ipMode": "0",
        "bhIpv4Addr": "192.168.24.133",
        "bhIpv6Addr": "fe80::aaaa:dcff:aaaa:aaaa",
        "macAddress": "2C:EA:DC:AA:AA:AA",
        "SWver": "GA5.19<br>V0.5.019.2041",
        "ipsecIp": "-",
        "lati": "49.112528",
        "longi": "-74.871969",
        "gpsStatus": "Location Acquired",
        "activeUECount": 2,
        "activeUECountTot": 2,
        "serial": "SC0220999999",
        "uptime": "08:24:14",
        "paTemp": "-",
        "bhStaticIpv6PrefixLen": "64"
    },
```
# /webapi/info

```
    "info": {
        "result": 1,
        "message": "",
        "feature": {
            "base": {
                "product": "4G LTE Network Extender",
                "loginL1": "4G LTE",
                "loginL2": "Network Extender",
                "productShort": "Network Extender",
                "brand": "verizon",
                "linkUserGuide": "https://www.verizon.com/support/lte-network-extender/",
                "linkAccount": "https://secure.verizon.com/signin",
                "linkAccountText": "My Verizon Wireless",
                "linkCommunity": "https://community.verizon.com/",
                "telSupport": "1-800-922-0204",
                "style": {
                    "ft": [
                        "verizon"
                    ]
                },
                "styleEx": [
                    "screen.ui"
                ],
                "md": "4116G",
                "poweredDate": "2026/04",
                "isForceChgDefPwd": true,
                "isShowPdtImg": true,
                "isShowMapSupportText": true,
                "isShowFooterLinkPane": true,
                "isShowFooterAccount": true,
                "isShowFooterHelp": true,
                "isLScreenSole": true,
                "isOnlyHttps": false,
                "menu": [
                    {
                        "key": "home",
                        "text": "Home"
                    },
                    {
                        "key": "devices",
                        "text": "Connected Devices"
                    },
                    {
                        "key": "settings",
                        "text": "Settings",
                        "sub": [
                            {
                                "key": "network",
                                "text": "Network",
                                "save": true
                            },
                            {
                                "key": "advanced",
                                "text": "Advanced",
                                "save": true
                            },
                            {
                                "key": "password",
                                "text": "Change Admin Password",
                                "save": true
                            },
                            {
                                "key": "timezone",
                                "text": "Time Zone"
                            },
                            {
                                "key": "reset",
                                "text": "Reset"
                            }
                        ]
                    },
                    {
                        "key": "about",
                        "text": "About",
                        "sub": [
                            {
                                "key": "status",
                                "text": "Status &amp; Alarms"
                            },
                            {
                                "key": "gps",
                                "text": "GPS"
                            },
                            {
                                "key": "performance",
                                "text": "Performance"
                            },
                            {
                                "key": "support",
                                "text": "Support"
                            }
                        ]
                    }
                ]
            },
            "tzCoreNetName": "Verizon",
            "quickRestart": true,
            "connectedUsers": true,
            "paTemperature": false,
            "ipv6": true,
            "endcX2Connection": false,
            "transmitPower": true,
            "transmitPowerSwitch": false,
            "cellsDetected": true,
            "powerRecommend": false,
            "lcdView": true,
            "startUpProgress": true,
            "serverStatus": true,
            "rebootReason": true,
            "gpsSignalChart": true,
            "gps": true
        },
        "permission": "",
        "mode": ""
    }
}
