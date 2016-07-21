### Install Imperio in your project folder and save as a dependency
```bash
npm install imperio --save
```

### Client Side Implementation
```javascript 
//client side hmtl
<script src='./dist/imperio.min.js'></script>
```
The above code needs to included on all client side html pages that make use of Imperio
```javascript
//desktop browser js
imperio.listenerRoomSetup();
```
One client sets up connection, generally the desktop browser, and listens for an emit from other clients. However, any client can setup and listen for a socket emit as long as the line above is in their js file. 
```javascript
//mobile browser js
const myElement = document.getElementById('element name');

imperio.emitRoomSetup();

imperio.gesture('swipe', myElement);
```
The other client(s), generally the mobile, need the above code in their js in order to emit a method from the imperio library. The `imperio.gesture()` method is just an example method from our library. Check out the features wiki to see the full suite of features available for development.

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
app.get('/:nonce', imperio.init(),
   (req, res) => {
     if (req.imperio.isDesktop) {
       res.sendFile(path.join(__dirname, "route/from/server/to/desktop/html/file"));
     } else if (req.imperio.isMobile) {
       res.render(path.join(__dirname, "route/from/server/to/mobile/html/file"));
     }
   }
 );
```
The above is the example of how a developer would implement a server GET route.Imperio.init() is included as middleware in your GET route. Check out the cookies on your desktop browser to find your nonce. Your `route/nonce` on both client urls finalizes the connection between Imperio and clients  

And that's it! Now go forth and build awesome things.


