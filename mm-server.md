The mm-server code is here:  .  The important API calls, or endpoints are as follows:
* POST '/picture'

This needs a body like this:
```
{
  directory: path, // required
  base_name: name, // name of picture
  options: {
    key: value
  }
}
```
This will take a picture and save it in the folder `path`.

* DELETE '/picture/:folder'

where folder is the directory of pictures to delete.  This will delete all the pictures in `folder`.

* PUT '/picture/:folder'

This will copy all the pictures in `folder` to the cloud node.