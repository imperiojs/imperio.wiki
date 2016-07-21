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
     console.log("we're hitting the server");
     if (req.imperio.isDesktop) {
       res.sendFile(path.join(__dirname, "index.html"));
       // res.render(`../client/browser.html`);
     } else if (req.imperio.isMobile) {
       console.log("hitting mobile now");
       // TODO if token is on request, sent to tap in appropriate room
       res.render(path.join(__dirname, "client/mobileSecurityPage"));
     }
   }
 );
```
The above is an example server GET route (using exp) 