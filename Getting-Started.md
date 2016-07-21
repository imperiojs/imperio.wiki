### Install Imperio in your project folder and save as a dependency
```bash
npm install imperio --save
```

### Client Side Implementation
```javascript 
//client side hmtl
<script src='./dist/imperio.min.js'></script>
```
The above code needs to included on all client side html pages that makes use of Imperio

```javascript
\\client js
```

### Server Side Implementation
Imperio serve side functions are currently Express middleware. Implementing Imperio will require Express to be installed and required. We use several Express middleware (body-parser, cookie-parser, useragent) which are invoked before imperio middleware is invoked. These middleware handle the creation of connection sessions and authenticates connections to these sessions.

```javascript
const imperio = require('imperio')(server);
```
Require the module and pass it the server object of your app

```javascript
app.use(express.static(path.join(`{path/from/server/to/node_modules}/node_modules/imperio`)));
```
Add a static route so your client will get the correct files from our node module

```javascript
app.get('/', imperio.init(),
   (req, res) => {
     if (req.imperio.isDesktop) {
       res.sendFile(path.join(__dirname, "route/from/server/to/desktop/html/file"));
     } else if (req.imperio.isMobile) {
       res.render(path.join(__dirname, "route/from/server/to/mobile/html/file"));
     }
   }
 );
```
The above is the example of how a developer would implement a server GET route. Imperio.init() is included as middleware in your GET route.

```javascript
app.post('/', imperio.init(),
  (req, res) => {
    if (req.imperio.isMobile) {
      if (req.imperio.connected) {
        res.sendFile(path.join(__dirname, "route/from/server/to/desktop/html/file");
      } else {
        res.sendFile(path.join(__dirname, "route/from/server/to/desktop/html/file");
      }
    } else {
      res.sendFile(path.join(__dirname, "route/to/404/page"));
    }
  }
);
```

The above is an example of how a developer would implement a POST route.


