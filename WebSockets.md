# Writing an Endpoint
Defining a WebSocket endpoint create this function in a path endpoint file:
```py
async def WEBSOCKET(portal : WSPortal):
    # Your code goes here!
    portal.close()
```

When handling WebSocket connections, your method of communication from the server is via the WSPortal object given to the function (which will be referred to as the portal object for this documentation).

The portal object has a couple methods usable by the endpoint function to handle the connection between server and client:

`portal.recv()`
- receives the next data frame from the client as either a string or as bytes
- has an optional timeout that will raise a WSRecvTimeoutError when failed

`portal.send(data)`
- sends a frame of data from the server to the client
- can handle string or byte typed data

`portal.close()`
- closes the connection between server and client
- can pass in a close code if you would like to replace the default 1000 close code

The portal object also has things like `portal.closed` and `portal.ping(timeout)` which can be used to check/modify the state of the connection between server and client.
