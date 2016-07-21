# Using the Client Methods
The front-end library is split into 3 main Categories: Emitter, Listener, and Connection Methods. Also, the Emitter and Listener methods can be categorized as Sensor based or Gesture based.

# Emitters
## Sensors:
We provide methods to read from the sharing device and send accelerometer, gyroscope, and gps data.
### Acceleration:
Add one of our acceleration sharing methods to your mobile device javascript and you can send movement data as it is read from the accelerometer. You can select to use data including or excluding gravity.  

**Note:** Android and iPhone devices report acceleration in opposite values.

```javascript
imperio.emitAcceleration.gravity(localCallback[optional], modifyDataCallback[optional]);
imperio.emitAcceleration.noGravity(localCallback[optional], modifyDataCallback[optional]);
```
**localCallback[optional]**

Optional parameter to define any action you would like to occur each time the event is fired.  This function will receive the Acceleration Object built each time the devicemotion event fires.  This is a great place to update the emitting devices view based on the new event.

**modifyDataCallback[optional]**

Optional final parameter to define a method for modifying the event data before it is sent to the connected listeners.  

**Acceleration Object**
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>x</td>
      <td>The amount of acceleration along the X axis. Rounded to the nearest whole number.</td>
    </tr>
    <tr>
      <td>y</td>
      <td>The amount of acceleration along the Y axis. Rounded to the nearest whole number.</td>
    </tr>
    <tr>
      <td>z</td>
      <td>The amount of acceleration along the Z axis. Rounded to the nearest whole number.</td>
    </tr>
  </tbody>
</table>
### Gyroscope:
This method allows you to share gyroscope data from your mobile device as it is read.  

```javascript
imperio.emitGyroscope(localCallback[optional], modifyDataCallback[optional]);
```
**localCallback[optional]**

Optional parameter to define any action you would like to occur each time the event is fired.  This function will receive the Gyroscope Object built each time the deviceorientation event fires.  This is a great place to update the emitting devices view based on the new event.

**modifyDataCallback[optional]**

Optional final parameter to define a method for modifying the event data before it is sent to the connected listeners.  

**Gyroscope Object**
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>alpha</td>
      <td>A number representing the motion of the device around the z axis, express in degrees with values ranging from 0 to 360, rounded to the nearest whole number.</td>
    </tr>
    <tr>
      <td>beta</td>
      <td>A number representing the motion of the device around the x axis, express in degrees with values ranging from -180 to 180, rounded to the nearest whole number. This represents a front to back motion of the device.</td>
    </tr>
    <tr>
      <td>gamma</td>
      <td>A number representing the motion of the device around the y axis, express in degrees with values ranging from -90 to 90, rounded to the nearest whole number. This represents a left to right motion of the device.</td>
    </tr>
  </tbody>
</table>

### Geolocation:
This method will request the current gps location and share with connected listening devices.

```javascript
imperio.emitGeoLocation(localCallback[optional], modifyDataCallback[optional]);
```
**localCallback[optional]**

Optional parameter to define any action you would like to occur when you invoke this method.  This function will receive the Geolocation Object defined below.  This is a great place to update the emitting devices view based on the new event.

**modifyDataCallback[optional]**

Optional final parameter to define a method for modifying the event data before it is sent to the connected listeners. 

**Geolocation Object**
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>coords</td>
      <td>Returns a <a href="/en-US/docs/Web/API/Coordinates" title="The Coordinates interface represents the position and altitude of the device on Earth, as well as the accuracy with which these properties are calculated."><code>Coordinates</code></a> object defining the current location.</td>
    </tr>
    <tr>
      <td>timestamp</td>
      <td>Returns a <a href="/en-US/docs/Web/API/DOMTimeStamp" title="The DOMTimeStamp type represents an absolute or relative amount of milliseconds, depending on the specification in which it appears."><code>DOMTimeStamp</code></a> representing the time at which the location was retrieved.</td>
    </tr>
  </tbody>
</table>

## Gestures:
This method adds an event listener for the gesture of your choice [(options)](https://github.com/imperiojs/imperio/blob/master/lib/client/Emitters/gesture.js) and emits that data to connected listening devices.

```javascript
imperio.gesture('gesture', htmlElement, localCallback[optional], modifyDataCallback[optional]);
```
**gesture**

This option determines which type of gesture to emit to any connected listener devices (options being swipe, tap, pan, pinch, rotate, press, pressUp).

**htmlElement**

Defines on which particular DOM element to attach the gesture recognizer.

**localCallback[optional]**

Optional parameter to define any action you would like to occur each time the event is fired.  This function will receive the event object received when the gesture fires as it's 1st parameter.  This is a great place to update the emitting devices view based on the new event.

**modifyDataCallback[optional]**

Optional final parameter to define a method for modifying the event data before it is sent to the connected listeners.  

## Event Object:
<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>type</td>
      <td>Name of the event. Like <code class="highlighter-rouge">pan</code>.</td>
    </tr>
    <tr>
      <td>start</td>
      <td>Boolean for continuous events (pinch, pan, rotate) to identify when the event begins.</td>
    </tr>
    <tr>
      <td>end</td>
      <td>Boolean for continuous events (pinch, pan, rotate) to identify when the event ends.</td>
    </tr>
    <tr>
      <td>deltaX</td>
      <td>Movement of the X axis.</td>
    </tr>
    <tr>
      <td>deltaY</td>
      <td>Movement of the Y axis.</td>
    </tr>
    <tr>
      <td>deltaTime</td>
      <td>Total time in ms since the first input.</td>
    </tr>
    <tr>
      <td>distance</td>
      <td>Distance moved.</td>
    </tr>
    <tr>
      <td>angle</td>
      <td>Angle moved.</td>
    </tr>
    <tr>
      <td>velocityX</td>
      <td>Velocity on the X axis, in px/ms.</td>
    </tr>
    <tr>
      <td>velocityY</td>
      <td>Velocity on the Y axis, in px/ms</td>
    </tr>
    <tr>
      <td>velocity</td>
      <td>Highest velocityX/Y value.</td>
    </tr>
    <tr>
      <td>direction</td>
      <td>Direction moved. Matches the <code class="highlighter-rouge">DIRECTION</code> constants.</td>
    </tr>
    <tr>
      <td>offsetDirection</td>
      <td>Direction moved from it’s starting point. Matches the <code class="highlighter-rouge">DIRECTION</code> constants.</td>
    </tr>
    <tr>
      <td>scale</td>
      <td>Scaling that has been done when multi-touch. 1 on a single touch.</td>
    </tr>
    <tr>
      <td>rotation</td>
      <td>Rotation (in deg) that has been done when multi-touch. 0 on a single touch.</td>
    </tr>
    <tr>
      <td>center</td>
      <td>Center position for multi-touch, or just the single pointer.</td>
    </tr>
    <tr>
      <td>srcEvent</td>
      <td>Source event object, type <code class="highlighter-rouge">TouchEvent</code>, <code class="highlighter-rouge">MouseEvent</code> or <code class="highlighter-rouge">PointerEvent</code>.</td>
    </tr>
    <tr>
      <td>target</td>
      <td>Target that received the event.</td>
    </tr>
    <tr>
      <td>pointerType</td>
      <td>Primary pointer type, could be <code class="highlighter-rouge">touch</code>, <code class="highlighter-rouge">mouse</code>, <code class="highlighter-rouge">pen</code> or <code class="highlighter-rouge">kinect</code>.</td>
    </tr>
    <tr>
      <td>eventType</td>
      <td>Event type, matches the <code class="highlighter-rouge">INPUT</code> constants.</td>
    </tr>
    <tr>
      <td>isFirst</td>
      <td><code class="highlighter-rouge">true</code> when the first input.</td>
    </tr>
    <tr>
      <td>isFinal</td>
      <td><code class="highlighter-rouge">true</code> when the final (last) input.</td>
    </tr>
    <tr>
      <td>pointers</td>
      <td>Array with all pointers, including the ended pointers (<code class="highlighter-rouge">touchend</code>, <code class="highlighter-rouge">mouseup</code>).</td>
    </tr>
    <tr>
      <td>changedPointers</td>
      <td>Array with all new/moved/lost pointers.</td>
    </tr>
    <tr>
      <td>preventDefault</td>
      <td>Reference to the <code class="highlighter-rouge">srcEvent.preventDefault()</code> method. Only for experts!</td>
    </tr>
  </tbody>
</table>

* The tap gesture receives the [mouseClick](https://developer.mozilla.org/en-US/docs/Web/API/MouseEvent) event from the global window.

## Discretionary Data:
In order to provide more flexibility and communication options, we also provide a data channel that you can use to send any other type of data that you choose.  This could be the current player's turn in a game for example.

```javascript
imperio.emitData(callback, data);
```
**callback**

Define any action you would like to occur each time you send data.  This function will receive whatever data you pass in as its first parameter. This is a great place to update the emitting devices view as well.

**data**

Use this data to pass information between devices for any purpose you desire. This may be a USVString, a Blob, an ArrayBuffer, or an ArrayBufferView.    

#Listeners
When you would like to take action upon 
#Connection:
You can access your socketID on the imperio object
```javascript
imperio.myID = null;
```
As well as the ID
imperio.otherIDs = null;
Check if webRTC is supported by client imperio.webRTCSupport will be true or false
```javascript
imperio.webRTCSupport = require('./webRTC/webRTCSupport.js');
```

imperio.webRTCConfiguration = { iceServers: [{ url: 'stun:stun.l.google.com:19302' }] };
// determines if current connection is socket or rtc
imperio.connectionType = null;
// initiate webRTC connection
imperio.webRTCConnect = require('./webRTC/webRTCConnect.js');
// will store the dataChannel where webRTC data will be passed
imperio.dataChannel = null;
// peerConnection stored on imperio
imperio.peerConnection = null;

// storage place for pointers to callback functions passed into handler functions
imperio.callbacks = {};
// sets up listener for motion data and emits object containing x,y,z coords
imperio.emitAcceleration = require('./Emitters/emitAcceleration.js');
// sets up a listener for location data and emits object containing coordinates and time
imperio.emitGeoLocation = require('./Emitters/emitGeoLocation.js');
// sets up a listener for orientation data and emits object containing alpha, beta, and gamma data
imperio.emitGyroscope = require('./Emitters/emitGyroscope.js');
// establishes connection to socket and shares room it should connnect to
imperio.emitRoomSetup = require('./Emitters/emitRoomSetup.js');
// emit any data you want
imperio.emitData = require('./Emitters/emitData.js');
// emits socket event to request nonce timeout data
imperio.requestNonceTimeout = require('./Emitters/requestNonceTimeout.js');
// sets up listener for tap event on listener
imperio.tapListener = require('./Listeners/tapListener.js');
// sets up listener for accel event/data on listener
imperio.geoLocationListener = require('./Listeners/geoLocationListener.js');
// sets up listener for location event/data on listener
imperio.accelerationListener = require('./Listeners/accelerationListener.js');
// sets up listener for gyro event/data on listener
imperio.gyroscopeListener = require('./Listeners/gyroscopeListener.js');
// establishes connection to socket and shares room it should connnect to
imperio.listenerRoomSetup = require('./Listeners/listenerRoomSetup.js');
// listen for data event
imperio.dataListener = require('./Listeners/dataListener.js');

imperio.gesture = require('./Emitters/gesture.js');
const events = ['pan', 'pinch', 'press', 'pressUp', 'rotate', 'swipe'];
events.forEach(event => {
  const eventHandler = `${event}Listener`;
  imperio[eventHandler] = callback => {
    imperio.callbacks[event] = callback;
    imperio.socket.on(event, eventObject => {
      if (callback) callback(eventObject);
    });
  };
});
// sets up listener for changes to client connections to the room
imperio.roomUpdate = require('./roomUpdate.js');
// sends updates on nonce timeouts to the browser
imperio.nonceTimeoutUpdate = require('./Listeners/nonceTimeoutUpdate.js');