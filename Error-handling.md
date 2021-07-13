### Handle errors
Handle errors using the third argument of

### Error codes
| Number | Type | Message | Description |
|-|-|-|-|
| 0 | Generic | Success | The operation executed successfully. |
| 1 | Wrong library usage | No data provided / Wrong file type | The file provided is in the wrong format. |
| 2 | User error | Not a GBX file | The file provided was not a GBX file, thus could not be parsed. |
| 3 | User error / Library limitation | Not a supported GBX format | The file provided GBX file was not part of a supported type (currently supported: map-, replay files). |
| 4 | User error | Unvalidated map | The file provided was a map file that is not validated. |
| 5 | User error | Unknown lookback error / file corruption | The file provided is corrupt and could not continue to parse. |
| 10 | Library limitation | Unknown index / [collection ID](GBX-Reference#collection-ids) | The file provided is part of a collection / decoration that isn't implemented by gbx.js natively. Refer to [this table](GBX-Reference#collection-ids) for what has been implemented. |