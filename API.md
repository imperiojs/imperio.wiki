# Using the Client Methods
The front-end library is split into 3 main Categories: Emitter, Listener, and Connection Methods. Also, the Emitter and Listener methods can be categorized as Sensor based or Gesture based.

# Emitters
## Sensors:
We provide methods to read from the sharing device and send accelerometer, gyroscope, and gps data. All emitter methods will dynamically switch between WebSockets and WebRTC for sending data. 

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

**Removing Acceleration**

You can remove the acceleration emitting listeners by invoking.

```javascript
imperio.emitAcceleration.removeGravity();
imperio.emitAcceleration.removeNoGravity();
```

###**Acceleration Object**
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
imperio.emitGyroscope.start(localCallback[optional], modifyDataCallback[optional]);
```
**localCallback[optional]**

Optional parameter to define any action you would like to occur each time the event is fired.  This function will receive the Gyroscope Object built each time the deviceorientation event fires.  This is a great place to update the emitting devices view based on the new event.

**modifyDataCallback[optional]**

Optional final parameter to define a method for modifying the event data before it is sent to the connected listeners.  

**Remove Gyroscope**

You can remove the gyroscope emitting listeners by invoking.
```javascript
imperio.emitGyroscope.remove();
```

###**Gyroscope Object**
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

###**Geolocation Object**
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

### Event Object:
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

**Note:** if no callback is desired just pass in null as the first argument.

**data**

Use this data to pass information between devices for any purpose you desire. This may be a USVString, a Blob, an ArrayBuffer, or an ArrayBufferView.    

#Listeners
When you would like to take action upon all the great data you can now receive, all you need to do is add the corresponding listener method.  All listener methods have the same structure and will dynamically switch between WebSockets and WebRTC for receiving data. 

To listen to acceleration data invoke the below method.
```javascript
imperio.accelerationListener(callback);
```

**Other listeners: _gyroscope, geoLocation, tap, data, pan, pinch, press, pressUp, rotate, and swipe._**

**callback**

Optional parameter to define the action you would like to occur each time the corresponding data is received.  This function will receive the corresponding data object ([acceleration](https://github.com/imperiojs/imperio/wiki/Features-page#acceleration-object), [gyroscope](https://github.com/imperiojs/imperio/wiki/Features-page#gyroscope-object), [geolocation](https://github.com/imperiojs/imperio/wiki/Features-page#geolocation-object), [gestures](https://github.com/imperiojs/imperio/wiki/Features-page#event-object)), or discretionary data, as its first parameter.  

#Connection
Establishing a connection is easy. The library is set up to use WebSockets and optionally WebRTC.  The listening device (desktop) will create a unique room that emitting devices (mobile) join when they load the page.

###WebSocket

**Desktop/Listener Code**
```javascript
imperio.listenerRoomSetup(callback[optional]);
```

**Mobile/Emitter Code**
```javascript
imperio.emitRoomSetup(callback[optional]);
```

**callback[optional]**

Optional parameter to define any action you would like to occur after the device establishes a connection to the socket server. This is a great place to let your users know a successful connection has been made.  This method also sets a property on the imperio object that can be used to display the current connection method, accessible at <code>imperio.connectionType</code>;

###WebRTC

If you would like to add WebRTC functionality to your page include the below method on both mobile and desktop pages.  When invoked, it will check for WebRTC support and only initiate a connection if that device is capable.

```javascript
imperio.webRTCConnect();
```

**Note:** For testing purposes we included the google STUN server, but you will want to reassign <code>imperio.webRTCConfiguration</code> if you are implementing in a production environment.
