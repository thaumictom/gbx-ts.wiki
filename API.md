## Classes
### GBX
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

### options
<table>
<thead>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Default value</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>data</td>
    <td><a href="https://developer.mozilla.org/en-US/docs/Web/API/File">File</a>, <a href="https://developer.mozilla.org/en-US/docs/Web/API/Blob">Blob</a>, <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint8Array">Uint8Array</a></td>
    <td></td>
    <td><b>Required.</b> Data to parse.</td>
  </tr>
  <tr>
    <td>force</td>
    <td>Boolean</td>
    <td>false</td>
    <td>If <code>true</code>, do not check whether data is using a supported type and parse anything. Important for <a href="https://github.com/ThaumicTom/gbx.js/wiki/Node-usage">Node.js usage</a>.</td>
  </tr>
  <tr>
    <td rowspan="2">thumbnail</td>
    <td>Boolean</td>
    <td>false</td>
    <td>If <code>true</code>, do not skip the thumbnail chunks and include them in the result.</td>
  </tr>
  <tr>
    <td>String</td>
    <td></td>
    <td>If <code>base64</code>, convert the thumbnail output to base64 (<a href="https://github.com/ThaumicTom/gbx.js/wiki/Node-usage">not compatible</a> with Node.js).</td>
  </tr>
  <tr>
    <td>onParse</td>
    <td>Function</td>
    <td></td>
    <td>See <a href="#onthumb">onParse</a></td>
  </tr>
  <tr>
    <td>onThumb</td>
    <td>Function</td>
    <td></td>
    <td>See <a href="#onthumb">onThumb</a></td>
  </tr>
</tbody>
</table>

## Functions
### onParse
Executes after the parsing (without the thumbnail) has been completed.
#### Parameters:
| Name | Type | Description |
|-|-|-|
| metadata | Array | An array composed with every information point of the headers parsed from the data. See [the GBX Reference](https://github.com/ThaumicTom/gbx.js/wiki/GBX-Reference) for a list. |
| errorMsg | String | Returns empty, unless the parsing failed. Learn [how to handle errors](https://github.com/ThaumicTom/gbx.js/wiki/Error-handling). |
| headerChunks | Array | The compiled header chunks in an array. For debugging purposes. |
| classID | Number | The class ID (identifies what GBX type the parser detected) used by the compiler. For debugging purposes. |

### onThumb
Executes after the thumbnail has been parsed. Only available if `thumbnail` is not set to `false`.
#### Parameters:
<table>
<thead>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">thumbnail</td>
    <td>Array</td>
    <td>If <code>thumbnail</code> is <code>true</code>, it will return an Array with bytes composing the thumbnail of the map.</td>
  </tr>
  <tr>
    <td>String</td>
    <td>If <code>thumbnail</code> is <code>base64</code> , it will return a string useable as <a href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs">Data URL</a> (<a href="https://github.com/ThaumicTom/gbx.js/wiki/Node-usage">not compatible</a> with Node.js).</td>
  </tr>
  <tr>
    <td>thumbnailSize</td>
    <td>Number</td>
    <td>The size of the thumbnail in bytes.</td>
  </tr>
  <tr>
    <td>headerChunks</td>
    <td>Array</td>
    <td>The compiled header chunks in an array. For debugging purposes.</td>
  </tr>
</tbody>
</table>