The mm-server code is here:  .  The important API calls, or endpoints are as follows:
POST '/picture'
| VERB | POST |
| PATH | /api/picture |
| URL Parameters | none |
| HEADER | none |
| BODY | {
  directory: path, // required
  base_name: name, // name of picture
  options: {
    key: value
  }
} |
