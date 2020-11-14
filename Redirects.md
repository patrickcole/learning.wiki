# Redirects

## HTTP Request Sequences

All communication is done via the `HTTP` protocol. Depending on what version the server has implemented it may be `HTTP/1.1`, `HTTP/2` or `HTTP/3`.

### 301 - Moved Permanently

1. &rarr; Browser `GET` requests url
1. &larr; Server responds with `301 - Moved Permanently` response along with **Response Header**: `Location: www.example.com/new-location`
1. &rarr; Browser `GET` requests new location.
1. &larr; Server responds with response body and status code of `200 - Ok`

