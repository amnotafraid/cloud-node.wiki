The cloud-node code is here:  [source code](https://github.com/amnotafraid/cloud-node).  This Node application is going to interface with the Magento2.  It has the code for socket.io which communicates (seemingly magically) between the mirror and the phone. It also serves the mm_web_app Angular4 app, which is designed to run on a phone.

## Serve the Angular 4 app

The Angular4 app is build with angular-cli `ng build`.  This creates some minified compressed files in the dist directory.  These need to be copied to the server at the root of the cloud-node in the dist directory.  Then, `server.js` will serve the Angular app with this code:
```
//Serve Angular App to Browser upon GET / request
main.use(express.static(path.join(__dirname, 'dist')));
```

## API call(s)

The important API calls, or endpoints are as follows:
* GET '/product/:upc'

It will return a JSON object that looks something like this:
```
{
  "name":"Superman Hat",
  "price":15,
  "product_url":"https://hats.razoyo.com/catalog/product/view/id/21",
  "picture_url":"https://hats.razoyo.com/media/catalog/product/s/c/screen_shot_2017-08-28_at_12.50.54_pm.png"
}
```