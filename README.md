# PERSCOM SDKs

Client SDKs for the [PERSCOM](https://perscom.io) Personnel Management System API, generated from the PERSCOM OpenAPI specification with [OpenAPI Generator](https://openapi-generator.tech).

## Available SDKs

| Language              | Directory                    | Package                                            |
| --------------------- | ---------------------------- | -------------------------------------------------- |
| TypeScript/JavaScript | [`typescript/`](typescript/) | [`perscom`](https://www.npmjs.com/package/perscom) |

## Features

- Typed API classes for the PERSCOM API, including users, roster, ranks, awards, qualifications, positions, specialties, units, groups, statuses, forms and submissions, events, calendars, documents, announcements, messages, tasks, newsfeed, and assignment, award, combat, qualification, rank, service and training records
- Typed request and response models
- Bearer token authentication
- Built on the Fetch API, with support for custom `fetch` implementations and request/response middleware
- Works in TypeScript and JavaScript, in Node.js and bundlers such as Webpack and Browserify

## Requirements

- A PERSCOM account with an API key
- Node.js with a global `fetch` (Node.js 18 or later), or a `fetch` implementation passed in through `fetchApi`
- TypeScript 4 or 5 when building from source

## Installation

```bash
npm install perscom
```

## Usage

```ts
import { Configuration, UsersApi, VersionUsersGetVersionEnum } from 'perscom'

const config = new Configuration({
  accessToken: process.env.PERSCOM_API_KEY,
})

const users = new UsersApi(config)

const response = await users.versionUsersGet({
  version: VersionUsersGetVersionEnum.V1,
})
```

Every API class follows the same pattern: create it with a `Configuration`, then call its methods. Each method also has a `...Raw` variant that returns the full HTTP response.

## Configuration

`Configuration` accepts the following options:

| Option        | Description                                                                 |
| ------------- | --------------------------------------------------------------------------- |
| `accessToken` | Your PERSCOM API key, sent as an `Authorization: Bearer` header             |
| `basePath`    | API base URL. Defaults to `https://api.perscom.io`                          |
| `headers`     | Headers to send with every request                                          |
| `fetchApi`    | A custom `fetch` implementation                                             |
| `middleware`  | Middleware to run before and after each request                             |

## Development

The SDK source in `typescript/src` is generated. Do not edit it by hand; change the OpenAPI specification or the templates in `typescript/out` and regenerate. Generator settings live in `config.json`.

```bash
cd typescript
npm install
npm run build
```

The package is published to npm by the GitHub Actions workflow in `.github/workflows/typescript.yml`.

## Support

- Deschutes Design Group: [deschutesdesigngroup.com](https://deschutesdesigngroup.com)
- PERSCOM: [perscom.io](https://perscom.io)
- Documentation and API reference: [docs.perscom.io](https://docs.perscom.io)

## License

Released under the MIT License. Copyright (c) Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md).
