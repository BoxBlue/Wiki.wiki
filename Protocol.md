BoxBlue Transfer Protocol
=========================

### Protocol

| Header        | Payload           |
| ------------- |:-------------:|
| 6 bytes      | up to 255  bytes |


### Header
| Magic | ID |Function Type | Storage Type | Sequence | Payload Length | 
| ----- |:----: |:----:|:--------:|:--------------:|:--------:|
|  0xFA | Number to identify data | See Table | See Table | Byte representing number from 0 - 255 | Byte representing number from 0 - 255 |

### Function Type
| Function | Value |
| -------- |:------:|
| Search | 0x00 |
| Sort | 0x01
| Store | 0x02 |
| Receive | 0x03 |
| Undefined| 0x04 - 0xFF|

### Storage Type

| Type | Value |
| -------- |:------:|
| Null | 0x00 |
| Text | 0x01
| Image | 0x02 |
| Audio | 0x03 |
| Video | 0x04
| Undefined | 0x05 - 0xFF |



