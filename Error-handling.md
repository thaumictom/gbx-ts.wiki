### Handle errors
Handle errors by using onParse(.., .., X)

=> if X === 1 -> do something

### Error codes
| Number | Type | Description |
|-|-|-|
| 0 | Wrong library usage | No data provided / Wrong file type |
| 1 | User error | Not a GBX file |
| 2 | User error / Library limitation | Not a supported GBX format |
| 3 | User error | Unvalidated map |
| 4 | User error | Unknown lookback error / file corruption |
| 10 | Library limitation | Unknown index / [collection ID](GBX-Reference#collection-ids) |
#### Error code 0
The file provided is in the wrong format.
#### Error code 1
The file provided was not a GBX file, thus could not be parsed.
#### Error code 2
The file provided GBX file was not part of a supported type.
#### Error code 3
The file provided was a map file that is not validated.
#### Error code 4
The file provided is corrupt and could not continue to parse.
#### Error code 10
The file provided is part of a collection / decoration that isn't implemented by gbx.js natively. Refer to [this table](GBX-Reference#collection-ids) for what has been implemented.