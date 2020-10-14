## new GBX(options)
Create a GBX instance

#### Parameters:
| Name    | Type   | Description             |
|---------|--------|-------------------------|
| options | Object | See [options](#options) |

#### Example:
```javascript
var GBX = new GBX({
    data: myInput,
    thumbnail: "base64",
    onParse: function(metadata) {
        console.log(metadata);
    }
});
```

## options
| Name | Type | Default | Description |
|-|-|-|-|
| data | Uint8Array | | **Required**. The byte array gbx.js should parse. |
| thumbnail | boolean / String | false | Whether the thumbnail should be included or skipped. While `true` is not much slower, it will include a large `Uint8Array`. Since a base 64 string is far more useful `"base64"` will convert the `Uint8Array` to a base 64 string, **however** note that it is **significantly** slower.  |
| onParse | function |  | See [onParse](#onparsemetadata-errormsg-timeelapsed) |

## functions
### onParse(metadata, errorMsg, timeElapsed)
Executes after the parsing has been completed.
#### Parameters:
| Name | Type | Description |
|-|-|-|
| metadata | Array | An array composed with every information point of the headers parsed from the data. See [the GBX Reference](https://github.com/ThaumicTom/gbx.js/wiki/GBX-Reference) for a full list. |
| errorMsg | String | Returns empty, unless the parsing failed. Learn [how to handle errors](https://github.com/ThaumicTom/gbx.js/wiki/Error-handling). |
| timeElapsed | Number | How long the parsing process took. |