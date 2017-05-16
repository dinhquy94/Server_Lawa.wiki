# Lawa Documentation
Welcome to LAWA documentation
## Getting started
###  Connect and send authentication to server
Lawa server require socketIO communicate server. By default, Lawa use address at **125.212.207.51** on port **18082**
Data structure is JSON.
1. Connect to server
Create SocketIO object, do connect to address **125.212.207.51** on port **18082**
2. Authentication
Server using an library you can find it at https://github.com/facundoolano/socketio-auth
Validation method:
On event 'connect' fired, you must emit an event include user/password parameters
For example:
```json 
var socket = io.connect('http://localhost');
socket.on('connect', function(){
  socket.emit('authentication', {username: "John", password: "secret"});
  socket.on('authenticated', function() {
    // use the socket as usual
  });
});
```
Auth error messages

When client authentication fails, the server will emit an unauthorized event with the failure reason:
```json 
socket.emit('authentication', {username: "John", password: "secret"});
socket.on('unauthorized', function(err){
  console.log("There was an error with the authentication:", err.message);
});
```
The value of err.message depends on the outcome of the authenticate function used in the server: if the callback receives an error its message is used, if the success parameter is false the message is 'Authentication failure'
 
After receiving the unauthorized event, the client is disconnected.
If validation success, client will recieve token_key on "authenticated" event as session key to validate request.
### Get current state 
User must emit three messages to get current state:
`JSONObject obj = new JSONObject();
 obj.put("token_key", token_key);
 mSocket.emit("requestCurrentLaserState", obj);
 mSocket.emit("requestCurrentState", obj);
 mSocket.emit("requestWarningStatus", obj);`

Data schema:

