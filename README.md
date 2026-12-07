# @kabinet/protocol

The kabinet protocol as JSON Schema (draft 2020-12): the versioned JSON contract between any kabinet backend
(Rust, PHP, Go or your own) and any frontend. The package's major version is the protocol's version.

Each schema's `$id` is where it is also served: `https://kabinethq.com/protocol/1/<name>.schema.json`.

```js
import records from '@kabinet/protocol/records.schema.json' with { type: 'json' }
```

`@kabinet/api` generates its TypeScript types from these schemas. The protocol itself is described at
[kabinethq.com/guide/protocol](https://kabinethq.com/guide/protocol).
