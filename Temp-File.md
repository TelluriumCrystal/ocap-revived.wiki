## Rationale
OCAP Revived streams all logged data to a temporary file every capture. In order to guarantee that execution happens at [O(1)](https://en.wikipedia.org/wiki/Time_complexity#Constant_time) (no matter how many decades' worth of data you have recorded) this file must be structured in such a way that it is never read, only written to. This means we cannot directly write a JSON during recording, as we would need to parse part of the JSON to figure out where to insert new data. There is no real standard for this sort of data (that this author is aware of) and thus a custom format needs to be defined. This wiki page documents that format.

## Temp File Format

The temporary file is always named `temp.data` and is normally deleted after being converted into a JSON during export. If it is still present after a mission has run then an error was encountered during export or the mission never called the OCAP exporter before ending. The file will be deleted if it is found during OCAP init.

The file consists of data "packets" separated by newlines. Each line of data is prefixed with an ID stating what type of packet it is and how information in the packet is organized. All data in packets is delimited by semicolons. Data in arrays is delimited by commas. Boolean values are represented by ints: `0` = `false` and `1` = `true`.

**Packet Types**
| ID | Type                      | Contents
|:--:|:-------------------------:|:-------
| 0  | Metadata                  | `[STR] OCAP Version` `[STR] Arma 3 Version`
| 1  | Mission Info Head         | `[STR] World Name` `[STR] Mission Name` `[STR] Mission Author` `[STR] Mission Date & Time`
| 2  | Mission Info Foot         | `[DBL] Mission Duration`
| 3  | Entity Info               | `[DBL] Timestamp` `[INT] Type` `[INT] ID` `[STR] Name` `[STR] Group` `[INT] Side`
| 4  | Entity Position           | `[DBL] Timestamp` `[DBL] X Coord` `[DBL] Y Coord` `[DBL] Azimuth`
| 5  | Entity Enter/Exit Vehicle | `[DBL] Timestamp` `[INT] Entity ID` `[INT] Vehicle ID` `[BOOL] Entered`
| 6  | Player [Dis]Connect       | `[DBL] Timestamp` `[INT] Entity ID` `[BOOL] Connected`
| 7  | Entity Respawned          | `[DBL] Timestamp` `[INT] Entity ID`
| 8  | Entity Killed             | `[DBL] Timestamp` `[INT] Entity ID`
| 9  | Entity [Un]Conscious      | `[DBL] Timestamp` `[INT] Entity ID` `[BOOL] Conscious`
| 10 | Entity Fired Weapon       | `[DBL] Timestamp` `[INT] Entity ID` `[STR] Projectile Type` `[DBL] Impact X Coord` `[DBL] Impact Y Coord`
| 11 | Entity Hit                | `[DBL] Timestamp` `[INT] Entity ID`

**Entity Types**
| Type | Description
|:----:|:-----------
| 0    |  Non-player unit
| 1    |  Player unit
| 2    |  Vehicle

**Entity Side**
| Side | Description
|:----:|:-----------
| 0    |  Civilian
| 1    |  Independent
| 2    |  Bluefor
| 3    |  Redfor

**Example data**
```
0;0.7.0;1.67
1;Altis;TestMission;TelluriumCrystal;04/07/2020 7:49:07
3;1.43;0;0;Latif Jalali;Alpha 1-1;0
8;34.22;0
2;52.53
```