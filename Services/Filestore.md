We are providing a publicly available `upload` endpoint for static files of up to `100 MB`:

- ![POST](https://img.shields.io/badge/-POST-green "POST") https://upload.filestore.lukso.network/upload

## Example with upload progress

```javascript
axios
  .post("https://upload.filestore.lukso.network/upload", formData, {
    headers: { "Content-Type": "multipart/form-data" },
    onUploadProgress: (progress) => {
      console.log(progress);
    },
  })
  .then((response) => {
    console.log("Success =>", response);
  })
  .catch((error) => {
    console.log("Error =>", error.toJSON());
  });
```

## Access to the files

https://filestore.lukso.network/${random-string}

## Example

Have a look at the complete Example
