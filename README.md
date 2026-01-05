# Quests

*Clean, elegant HTTP requests for Duck.*

```
     .---.
    /     \
    \.@-@./      "Why make HTTP hard
    /`\_/`\       when it could be
   //  _  \\      this simple?"
  | \     )|_
 /`\_`>  <_/ \
 \__/'---'\__/
```

## What Is This?

Quests is a Duck library that makes HTTP requests feel natural. No boilerplate, no ceremony - just clean, readable code.

## Install

First, you need [Goose](https://github.com/konacodes/duck-lang):

```bash
curl -fsSL https://raw.githubusercontent.com/konacodes/duck-lang/master/install.sh | bash
```

Then install Quests:

```bash
goose install konacodes/quests v1.0.0
```

## Quick Start

```duck
-- Import the library
quack [migrate "git+konacodes/quests" as quest]

-- Simple GET request
quack [let response be quest.get("https://api.github.com")]
quack [print response.body]

-- Check if it worked
quack [if quest.is-ok(response) then
  quack [print "Success!"]
]
```

## Usage Examples

### Simple Requests

```duck
quack [migrate "git+konacodes/quests" as quest]

-- GET request
quack [let data be quest.get("https://httpbin.org/get")]

-- POST request
quack [let result be quest.post("https://httpbin.org/post", "Hello, server!")]
```

### Working with JSON

```duck
-- GET and automatically parse JSON
quack [let user be quest.get-json("https://api.github.com/users/octocat")]
quack [print user.name]  -- "The Octocat"

-- POST JSON data
quack [let payload be struct(name: "Duck", awesome: true)]
quack [let response be quest.post-json("https://api.example.com/users", payload)]
```

### Custom Headers

```duck
-- Add headers to requests
quack [let headers be list("Authorization", "Bearer my-token")]
quack [let response be quest.get-with-headers("https://api.example.com/private", headers)]
```

### Request Builder (For Complex Requests)

```duck
-- Build a complex request step by step
quack [let response be
  quest.build-post("https://api.example.com/data")
  |> quest.with-auth("my-api-token")
  |> quest.with-json-body(my-data)
  |> quest.send()
]

-- Or without pipe operator:
quack [let req be quest.build-get("https://api.example.com")]
quack [req becomes quest.with-header(req, "Accept", "application/json")]
quack [req becomes quest.with-auth(req, "my-token")]
quack [let response be quest.send(req)]
```

### URL Building

```duck
-- Build URLs with query parameters
quack [let url be quest.with-query("https://api.example.com/search", list(
  "q", "duck language",
  "page", "1"
))]
-- Result: https://api.example.com/search?q=duck%20language&page=1
```

## Response Handling

Every response includes:
- `status` - HTTP status code (200, 404, etc.)
- `body` - Response body as string
- `headers` - List of header key-value pairs

```duck
quack [let response be quest.get("https://example.com")]

-- Check status
quack [if quest.is-ok(response) then
  quack [print "Success!"]
]

quack [if quest.is-client-error(response) then
  quack [print "Something's wrong with our request"]
]

quack [if quest.is-server-error(response) then
  quack [print "Server is having a bad day"]
]

-- Get human-readable status
quack [print quest.status-text(response)]  -- "OK", "Not Found", etc.
```

## Available Functions

### Simple Requests
| Function | Description |
|----------|-------------|
| `get(url)` | Simple GET request |
| `post(url, body)` | Simple POST request |
| `get-with-headers(url, headers)` | GET with custom headers |
| `post-with-headers(url, body, headers)` | POST with custom headers |

### JSON Helpers
| Function | Description |
|----------|-------------|
| `get-json(url)` | GET and parse JSON response |
| `post-json(url, data)` | POST data as JSON |

### Response Helpers
| Function | Description |
|----------|-------------|
| `is-ok(response)` | Check if status is 2xx |
| `is-redirect(response)` | Check if status is 3xx |
| `is-client-error(response)` | Check if status is 4xx |
| `is-server-error(response)` | Check if status is 5xx |
| `status-text(response)` | Get human-readable status |

### Request Builder
| Function | Description |
|----------|-------------|
| `build-get(url)` | Start building a GET request |
| `build-post(url)` | Start building a POST request |
| `with-header(req, key, value)` | Add a header |
| `with-auth(req, token)` | Add Bearer token auth |
| `with-basic-auth(req, user, pass)` | Add Basic auth |
| `with-body(req, content)` | Set request body |
| `with-json-body(req, data)` | Set JSON body |
| `as-json(req)` | Add JSON content type |
| `send(req)` | Execute the request |

### Utilities
| Function | Description |
|----------|-------------|
| `url-encode(text)` | URL-encode a string |
| `build-query(params)` | Build query string from pairs |
| `with-query(url, params)` | Add query params to URL |

## Why "Quests"?

Because every HTTP request is a little adventure. Sometimes you find treasure (200 OK). Sometimes you get lost (404). Sometimes the dragon wins (500).

The duck is always up for a quest.

---

*A [Duck Language](https://github.com/konacodes/duck-lang) library. Quack responsibly.*
