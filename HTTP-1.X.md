# Writing an Endpoint
Lapis' native HTTP 1/1.1 request handler supports all methods offered by python's native `http.HTTPMethod` enum which include the following methods:
- CONNECT
- DELETE
- GET
- HEAD
- OPTIONS
- PATCH
- POST
- PUT
- TRACE

Where declaring an endpoint is as simple as writing:
```py
from lapis import Request, Response

async def GET (request : Request) -> Response:
     # ...

async def POST (request : Request) -> Response:
     # ...

async def [Method Here] (request : Request) -> Response:
     # ...
```

where you can fill in any method you would like to handle

## Reading Request Data
A Request contains the URL query parameters, headers, and body. 
Query parameter values are grouped into lists, even when a key appears only once. 
For example, `?tag=red&tag=blue` becomes `{"tag": ["red", "blue"]}` and `?param=value` becomes `{"param": ["value"]}`.

```py
async def GET(request: Request) -> Response:
    tags = request.query_params.get("tag", [])
    return Response.json({"tags": tags})
```

For JSON request bodies, use `Request.json()`. It decodes the body into Python data; malformed JSON results in a 400 Bad Request.

```py
async def POST(request: Request) -> Response:
    data = request.json()
    return Response.json({"received": data}, status_code=201)
```

`Response.json()` serializes the data and sets the JSON content type automatically.

## Sending a Response
HTTP endpoints are expected to return a Response object (or variant of the Response object that you may see later)

A basic Response object can be created by writing the following:
```py
response : Response = Response(status_code=200)
```

However, you can also edit other properties of the response such as the response headers, cookies, and body.

With this knowledge we can write a full endpoint:
```py
async def GET (request: Request) -> Response:
     return Response(status_code=200)
```

Now you have the foundational knowledge of writing a HTTP 1/1.1 endpoint in Lapis!

## Streaming Responses
Streaming responses back to the client can be done using the `StreamedResponse` class that takes in a stream of type AsyncGenerator[bytes, none]

Here is an example of streaming responses back to the client
```py
async def get_stream(req : Request) -> AsyncGenerator[bytes, None]:
    await asyncio.sleep(1)
    yield b"Hello"
    await asyncio.sleep(1)
    yield b" World!"
    await asyncio.sleep(1)
    

async def GET(req : Request) -> StreamedResponse:
    return StreamedResponse(stream=get_stream, status_code=200)
```