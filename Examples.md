## Examples

### Read a file from an input
To read a file from a simple input convert the target file from the input to a Uint8Array asynchronously.

```html
<input type="file" id="myfile">
```

```javascript
function readFile(file) {
    return new Promise((res, rej) => {
        let fr = new FileReader();
        fr.addEventListener("loadend", e => res(e.target.result));
        fr.addEventListener("error", rej);
        fr.readAsArrayBuffer(file);
    });
}

async function main(file) {
    let fileBuffer = new Uint8Array(await readFile(file));
    readGbx(fileBuffer);
}

document.querySelector("#myfile").addEventListener("change", e => {
    let file = e.target.files[0];
    main(file);
});

// Your result
console.log(metadata)
```

### Display thumbnail
To display the map thumbnail, first consider if there is any to not throw an error. Convert the Uint8Array to Base64 and include it in an image src for example. Note, that the map thumbnail is explicitly in jpg format.

```javascript
if(metadata.thumbnailSize > 0) {
    document.querySelector("img").src = "data:image/jpg;base64," + toBase64(metadata.thumbnail);
}
```
