We are providing a publicly available `upload` endpoint for static files of up to `100 MB`:

- ![POST](https://img.shields.io/badge/-POST-green "POST") [https://upload.filestore.lukso.network/upload](https://upload.filestore.lukso.network/upload)

The hash of the file is the same, as if it was uploaded to [IPFS](IPFS), with the exception, that we need to provide the `file-type`, so that the browser can know how to handle it.

```bash
curl --location --request POST 'https://upload.filestore.lukso.network/upload' \
--form 'file=@"/{path}/{to}/{image}.jpg"'
```

## Example with upload progress

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Upload Progress Exapmle</title>
  </head>
  <body>
    <p>Press F12 and open the console</p>
    <form
      method="post"
      enctype="multipart/form-data"
      style="background: gainsboro; padding: 10px; width: 400px"
    >
      <input type="file" name="file" />
      <input type="submit" value="Upload File" name="submit" />
    </form>
  </body>
  <script src="https://cdn.jsdelivr.net/npm/axios@0.21.1/dist/axios.min.js"></script>
  <script>
    const form = document.querySelector("form");

    form.addEventListener("submit", (event) => {
      event.preventDefault();

      const formData = new FormData();
      const file = document.querySelector("input");
      formData.append("file", file.files[0]);

      axios
        .post("https://upload.filestore.lukso.network/upload", formData, {
          headers: { "Content-Type": "multipart/form-data" },
          onUploadProgress: (progress) => {
            console.log(progress);
          },
        })
        .then((response) => {
          console.log("Success ========>", response);
          console.log("You can access the file here:");
          console.log(response.data.imageUrl);
        })
        .catch((error) => {
          console.log("Error ========>", error.toJSON());
        });
    });
  </script>
</html>
```

## Access to the Files

The uploaded files are are retrievable via the following URL:<br/>
`https://filestore.lukso.network/${hash-of-uploaded-file}.${file-type}` eg. <br/>
`https://filestore.lukso.network/QmaxUt9SirznVvEEcXPHy3VoNwNieaeZPKdAr7qyg7hKMS.png`
