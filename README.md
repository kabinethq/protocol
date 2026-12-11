# @kabinet/protocol

The kabinet protocol as JSON Schema (draft 2020-12): the versioned JSON contract between any kabinet backend
and any kabinet frontend. For people writing a backend, a client or a test suite against the protocol.

The package's version is the protocol's version. **1.x is pre-stable:** a minor version may rename, move or drop
fields, so keep the backend and the frontend on the same minor. 2.0 will be the first stable version.

## Install

```sh
npm install @kabinet/protocol
```

## Use

Each schema is a file of its own (`records`, `resource`, `bootstrap`, `actions`, `fields`, `page`, `metrics`,
`notifications`, `auth`, `common`):

```js
import records from '@kabinet/protocol/records.schema.json' with { type: 'json' }
```

Each schema's `$id` is also where it is served: `https://kabinethq.com/protocol/1/<name>.schema.json`. The
schemas `$ref` each other by relative path, so add all of them to your validator (Ajv: `addSchema`) before
compiling one.

## Learn more

- The protocol, explained: https://kabinethq.com/guide/protocol
- [`@kabinet/api`](https://www.npmjs.com/package/@kabinet/api): the TypeScript client, its types generated from
  these schemas

## License

MIT
