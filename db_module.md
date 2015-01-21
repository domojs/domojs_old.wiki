# Introduction

The database required by domojs is a [redis](http://redis.io) database. It exposes a `db` property on the global `$` variable. The `db` property is actually a [redis client](https://github.com/mranney/node_redis) initialized with the [settings](settings_module). If any of the settings changes, the client is rebuilt from the new settings.