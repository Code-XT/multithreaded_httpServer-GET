# Multithreaded HTTP Proxy Server with LRU Cache

A forward HTTP proxy for GET requests, written in C-style code with POSIX sockets, pthreads and a
semaphore, that caches responses in memory and evicts the least recently used entry.

## What it does

- Accepts client connections on a port given on the command line and forwards HTTP/1.0 and
  HTTP/1.1 GET requests to the target server (port 80 unless the request specifies another).
- Streams the server's response back to the client and stores it in an in-memory cache.
- Serves repeated identical requests from the cache without contacting the server.
- Handles each client in its own thread; at most 400 clients are served at the same time.
- Returns a `500 Internal Server Error` page when the request has no host or path, uses an
  unsupported HTTP version, or the upstream server cannot be reached. Methods other than GET are not proxied.

## How it works

- `main` binds a listening socket (`SO_REUSEADDR`, backlog 400) and starts a pthread per
  accepted connection.
- A counting semaphore initialised to `MAX_CLIENTS` (400) limits how many threads handle
  requests at once; each thread waits on it at the start and posts it when done.
- The thread reads the request until the end of the headers, then looks it up in the cache.
  The cache key is the full raw request text.
- On a miss, the request is parsed, rewritten with `Connection: close` (and a `Host` header if
  missing), sent upstream, and the response is relayed to the client in 4 KB chunks while being
  collected for the cache.
- The cache is a singly linked list protected by a pthread mutex. Each entry records the time it
  was last accessed; a cache hit updates that time.
- Eviction: responses larger than about 10 MB are not cached. Before adding an entry, entries with the
  oldest access time are removed until the total cache size fits under 200 MB.
- `proxy_parse.c` / `proxy_parse.h` is an HTTP request-parsing library (credited in its header to
  Matvey Arye, COS 518) used to parse the request line and headers.

## Known limitations

- Responses are stored as null-terminated strings, so binary bodies are not cached correctly.
- No HTTPS (`CONNECT`) support.
- `remove_cache_element` takes the same non-recursive mutex already held by `add_cache_element`,
  so the eviction path can block once the cache is full.

## Building

Requires a POSIX system (Linux, macOS) and `g++`. The sources are `.c` files, but the Makefile
compiles them with `g++`, and they currently rely on C++ rules to compile (plain `gcc` rejects
them).

```sh
make          # builds ./proxy
make clean    # removes ./proxy and the object files
```

## Running

```sh
./proxy 8080
curl -x localhost:8080 http://example.com
```

Any HTTP client or browser can use it by setting `localhost:<port>` as the HTTP proxy.
