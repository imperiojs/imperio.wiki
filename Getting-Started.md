### Install Imperio in your project folder and save as a dependency
```bash
npm install imperio --save
```

### Client Side Implementation
```javascript 
<script src='./dist/imperio.min.js'></script>
```
The above code needs to included on all client side html pages that makes use of Imperio

### Server Side Implementation

```javascript
const imperio = require('imperio')(server);
```
Require the module and pass it the server object of your app

```javascript
app.use(express.static(path.join(`{path/from/server/to/node_modules}/node_modules/imperio`)));
```
Add a static route so your client will get the correct files from our node module
