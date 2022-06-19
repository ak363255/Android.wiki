Okhttp interceptors

By using interceptors we can monitor,rewrite and retry the api call.

Types of interceptors

1. Application interceptors - these are the interceptors added between Application code and okhttp core libray
2. Network interceptors-- these are the interceptors added between okhttp core library and server.


Real use cases of interceptors

1. Logging the error centrally
2. Caching the response at network interceptors
3. Adding header liker tokens centrally.