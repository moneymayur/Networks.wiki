Write Through-> Write to cache and db

Write Around -> Write it to db. When a new read happens then only write to cache

Write Back -> Write data only to cache. A separate async service will write it to db

Consistent Hash -> go clockwise and the 1st server will serve the request