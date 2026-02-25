# The Basics
Lapis uses your API directory in your project (by default this is api/)
```
project/
├── api/
│   ├── users/
│   │   └── path.py
│   ├── posts/
│   │   └── path.py
│   └── path.py
└── main.py
```

where it looks for **path.py** files in signify where endpoints are in your server.

The example above creates the following API endpoints:
* /
* /user
* /posts

## Restrictions

The names of each folder must be able to be a valid section of a URL path.
This means that:
- The path must start with a forward slash `/`
- Each folder name may only contain:
  - letters `a–z` or `A–Z`
  - numbers `0–9`
  - periods `.`
  - underscores `_`
  - hyphens `-`
- Folder names must **not contain spaces**
- Folder names must **not contain reserved URL characters** (such as `?`, `#`, `&`, `:`, etc.)
- Multiple folders must be separated by a single forward slash `/`
- Empty folder names (e.g., `//`) are not allowed

# Slugs
To define an endpoint reachable by a slug in Lapis, create a folder in your API directory following the format:

`[<slug name here>]`

where the slugs can be retrieved when the server handles the connection

```py
from lapis import Request, Response

async def GET(req : Request) -> Response:
    slugs : dict[str, str] = req.slugs

    return Response(status_code=200, body=f"the slugs were: {slugs}")
```

An example use of slugs would be in this project:
```
project
├── api
│   ├── path.py
│   └── users
│       ├── [userid]
│       │   └── path.py
│       └── path.py
└── main.py
```

where you can handle requests regarding a specific user via their userid.

## Nested Slugs
Slugs can also be nested within each other and is as simple as creating a slug folder within the directory/subdirectories of another slug folder.

When handling multiple slugs, they will each be given as a key-value pair in the endpoint function as a dictionary

```json
{
  "slug1": "example_value",
  "slug2": "another_example_value"
  ...
}
```

Examples of use cases include cases like
```
project
├── api
│   └── stores
│       └── [storeid]
│           ├── items
│           │   ├── [itemid]
│           │   │   └── path.py
│           │   └── path.py
│           └── subscriptions
│               ├── [subid]
│               │   └── path.py
│               └── path.py
└── main.py
```
or this monstrosity
```
project
├── api
│   └── [slug1]
│       └── [slug2]
│           └── ...
└── main.py
```

## Restrictions

When creating slug endpoints there are some restrictions to the structure of the directory in order to prevent overlapping slugs/endpoints

Firstly, nested slugs cannot have matching names with slugs they are nested in or nested within them.

Directories like:
```
project
├── api
│   └── [slug1]
│       └── [slug1]
│           └── [slug2]
└── main.py
```
or
```
project
├── api
│   └── [slug2]
│       └── [slug1]
│           └── [slug1]
└── main.py
```
are not valid because [slug1] is present multiple times.

Secondly, slug endpoints cannot overlap where the structure of 2 slug directories match.

An example of this is the following example:
- `/[user]/comments/[commentid]/replies`
- `/[post]/comments/[commentid]/replies`

or here:
- `/[user]/settings`
- `/[organization]/settings`

where while the slugs differ in name, the overall structure of the directories are identical