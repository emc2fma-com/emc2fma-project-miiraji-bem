# Business Entity Manager (BEM) — Generic CRUD Engine

A schema-agnostic REST API engine for managing any business entity through a single unified CRUD interface.

Rather than coupling the API to a fixed data model, this engine treats the entity shape as a consumer-defined concern — you bring the schema, the engine provides the REST backbone, persistence, caching, pagination, filtering, sorting, and built-in entity versioning out of the box.

## Table of Contents

- [How It Works](#how-it-works)
- [Entity Versioning](#entity-versioning)
- [Getting Started](#getting-started)
- [Prerequisites](#prerequisites)
- [Environment Variables](#environment-variables)
- [API Reference](#api-reference)
- [Request & Response Format](#request--response-format)

---

## How It Works

The engine exposes five standard operations — **Create, Read, Update, Delete, and List** — over any entity you configure. Because the request and response bodies are open objects, the engine imposes no fixed field constraints. The consumer defines the entity structure and passes it through the standard endpoints.

Key capabilities provided by the engine:

- **Entity versioning** — every entity maintains a version number. Publishing an entity increments the version and archives the previous one. Only one version is active at a time while. We could also restore to previous version.
- **META DATA** — every entity maintains its own metdata information to idenfity creater/modifier and creation/modification timeline - `createdAt`, `createdBy`, `updatedAt`, `updatedBy`
- **Publish/Draft states** — each entity has a `publishedStatus` that determines whether it is usable by consumers. Drafts can be edited freely in place; publishing creates a new permanent version.
- **Dynamic filtering and sorting** — the List endpoint accepts a `filters` object and a `sort` map at runtime, enabling flexible querying without custom endpoints.
- **Pagination** — all list responses include `currentPage`, `totalPages`, and `totalCount`.
- **Uniform response envelope** — every response is wrapped in a consistent `RestResponse` object carrying a `responseCode`, the `response` payload, and an optional `error` block.
- **MongoDB persistence** — entities and their version history are stored in a configurable collection.
- **Redis caching** — a Redis layer sits in front of persistence for read performance.
- **Winston logging** — structured logging throughout.

---

## Entity Versioning

Every entity has a version number that is exposed in the response. The versioning behaviour is driven by the `publishedStatus` value passed to create and update operations.

### Version States

| Status      | Meaning                                                                      |
| ----------- | ---------------------------------------------------------------------------- |
| `draft`     | The entity is saved but not usable by consumers. Work in progress.           |
| `published` | The current usable version of the entity. Consumers resolve to this version. |

Only one version is active per entity at any time.

### How Versioning Works

**Creating an entity** (`POST /`) initialises the entity at version `1` with the given `publishedStatus`.

**Updating with `draft`** (`PUT /{id}?publishedStatus=draft`) overwrites the current draft in place. No new version is created and the version number does not change. Use this to iterate on an entity before committing it.

**Updating with `published`** (`PUT /{id}?publishedStatus=published`) promotes the entity to a new published version. The version number is incremented and the previous published version is archived in history.

### Example Lifecycle

```
POST /  publishedStatus=draft
└── version 1 — draft        ← entity created, not yet usable

PUT /{id}  publishedStatus=draft
└── version 1 — draft        ← draft updated in place, no version change

PUT /{id}  publishedStatus=published
└── version 2 — published    ← new version created, now usable by consumers
    version 1 — archived

PUT /{id}  publishedStatus=draft
└── version 2 — published    ← still active
    version 3 — draft        ← new draft being worked on

PUT /{id}  publishedStatus=published
└── version 4 — published    ← new usable version
    version 2 — archived
    version 1 — archived
```

---

## Getting Started

Follow these three steps to configure and run the engine.

### Step 1 — Define Your Entity Types

Open the `types/` folder and fill in the type definitions for your entity. These types determine the shape of data flowing through the API and are used across the engine at build time.

```
types/
├── create-request.ts   # Fields accepted when creating an entity
├── get-response.ts     # Shape of each record returned by Get /id
├── list-request.ts     # Fields accepted when creating an entity
├── list-response.ts    # Shape of each record returned by POST /all with pagination
└── update-request.ts   # Fields accepted when updating an entity
```

Define your fields in each file according to your business entity. For example:

```typescript
// types/create-request.ts
export type CreateRequest {
  id: string;
  name: string;
  type: string;
  region: string;
}
```

### Step 2 — Configure Environment Variables

Copy the `.env.example` file to `.env` at the root of the project and fill in your values. See the full [Environment Variables](#environment-variables) reference below.

### Step 3 — Run the Application

Once your types and environment are configured, execute the run script for your platform:

**Windows**

```bat
./run.bat
```

**Linux / macOS**

```sh
./run.sh
```

**Docker & K8**

```sh
docker run --env-file .env -p 4001:4001 -v <path-to-types-folder>/types:/app/types emc2fma/emc2fma.com-bem:v0.0.1
```

The script will install dependencies, generate routes, build, and start the server. Once running, the API will be available at:

```
http://localhost:{PORT}/{API_CONTEXT}
```

The Swagger UI will be available at:

```
http://localhost:{PORT}/{API_CONTEXT}/docs/
```

---

## Prerequisites

- A running **MongoDB** instance - preferred version 7 and above
- A running **Redis** instance -preferred version 5 and above
- [Node.js](https://nodejs.org/) v18 or later
- [npm](https://www.npmjs.com/)
- Supports validation for all Typescript types.

---

## Environment Variables

```dotenv
# ── Server ────────────────────────────────────────────────
PORT=4001
API_CONTEXT=/<>

# ── Database — MongoDB ────────────────────────────────────
DB_TYPE=mongo
MONGO_CLUSTER_URL=<host>:27017
MONGO_DB_USER=
MONGO_DB_PWD=
MONGO_DB_NAME=
MONGO_COLLECTION=
MONGO_AUTH_DB=              # Leave blank to use MONGO_DB_NAME as auth source

# ── Logger ────────────────────────────────────────────────
LOGGER=winston

# ── Cache — Redis ─────────────────────────────────────────
CACHE_TYPE=redis
REDIS_CLUSTER_URL=<host>:6379
REDIS_USER=
REDIS_PWD=

# ── CORS ──────────────────────────────────────────────────
ENABLE_CORS=false
```

### Variable Reference

| Variable              | Description                                        | Default           |
| --------------------- | -------------------------------------------------- | ----------------- |
| `PORT`                | Port the service listens on                        | `4001`            |
| `API_CONTEXT`         | Base path prefix for all routes                    | `/<>r`            |
| `DB_TYPE`             | Database engine                                    | `mongo`           |
| `MONGO_CLUSTER_URL`   | MongoDB host and port                              | `127.0.0.1:27017` |
| `MONGO_DB_USER`       | MongoDB username                                   | —                 |
| `MONGO_DB_PWD`        | MongoDB password                                   | —                 |
| `MONGO_DB_NAME`       | Target database name                               | —                 |
| `MONGO_COLLECTION`    | Collection where entities are stored               | ``                |
| `MONGO_AUTH_DB`       | Auth source DB — blank defaults to `MONGO_DB_NAME` | _(empty)_         |
| `LOGGER`              | Logging library                                    | `winston`         |
| `CACHE_TYPE`          | Cache engine                                       | `redis`           |
| `REDIS_CLUSTER_URL`   | Redis host and port                                | `127.0.0.1:6379`  |
| `REDIS_USER`          | Redis username                                     | —                 |
| `REDIS_PWD`           | Redis password                                     | —                 |
| `ENABLE_CORS`         | Enable CORS middleware                             | `false`           |
| `CORS_ALLOW_ORIGIN`   | Array of Origin host                               | undefined         |
| `CORS_ALLOW_METHODS`  | Array of allowed methods                           | undefined         |
| `CORS_ALLOW_HEADERS`  | Array of allowed headers                           | undefined         |
| `CORS_EXPOSE_HEADERS` | Array of headers exposed                           | undefined         |
| `CORS_CREDS`          | Set if Auth headers allowed                        | true              |
| `MAX_AGE`             | CORS cache duration                                | 5s                |

> **Note:** Never commit `.env` to version control. Add it to `.gitignore`.

---

## API Reference

All endpoints are served under the base path defined by `API_CONTEXT` (default: `/user`).

The Swagger UI is available at: `{BASE_URL}/user/docs/`

---

### `POST /` — Create Entity

Creates a new entity at version `1` with the specified `publishedStatus`.

**Query Parameters**

| Parameter         | Type     | Required | Description                             |
| ----------------- | -------- | -------- | --------------------------------------- |
| `publishedStatus` | `string` | ✅       | Initial status — `draft` or `published` |

**Request Body** — open object, consumer-defined

```json
{
  "name": "Acme Corp",
  "type": "vendor",
  "region": "APAC"
}
```

**Response**

```json
{
  "responseCode": 201,
  "response": "64f1a2b3c4d5e6f7a8b9c0d1"
}
```

> `response` is the ID of the newly created entity.

---

### `GET /{id}` — Get Entity

Fetches the currently active version of the entity by ID.

**Path Parameters**

| Parameter | Required | Description   |
| --------- | -------- | ------------- |
| `id`      | ✅       | The entity ID |

**Response**

```json
{
  "responseCode": 200,
  "response": {
    "id": "64f1a2b3c4d5e6f7a8b9c0d1",
    "name": "Acme Corp",
    "type": "vendor",
    "region": "APAC",
    "version": {
      "version": 2,
      "recent": true,
      "latest": false,
      "status": "draft"
    },
    "createdAt": "",
    "createdBy": "User1",
    "updatedAt": "",
    "updatedBy": "User3"
  }
}
```

---

### `PUT /{id}` — Update Entity

Updates the entity. Behaviour depends on `publishedStatus`:

- **`draft`** — overwrites the current draft in place. Version number does not change.
- **`published`** — creates a new published version, incrementing the version number. The previous published version is archived.

**Path Parameters**

| Parameter | Required | Description   |
| --------- | -------- | ------------- |
| `id`      | ✅       | The entity ID |

**Query Parameters**

| Parameter         | Type     | Required | Description                                                     |
| ----------------- | -------- | -------- | --------------------------------------------------------------- |
| `publishedStatus` | `string` | ✅       | `draft` to update in place, `published` to create a new version |

**Request Body** — open object, consumer-defined

```json
{
  "name": "Acme Corporation",
  "region": "EMEA"
}
```

**Response**

```json
{
  "responseCode": 200,
  "response": true
}
```

---

### `DELETE /{id}` — Delete Entity

Permanently removes the entity and all its version history by ID.

**Path Parameters**

| Parameter | Required | Description   |
| --------- | -------- | ------------- |
| `id`      | ✅       | The entity ID |

**Response**

```json
{
  "responseCode": 200,
  "response": true
}
```

---

### `POST /all` — List Entities

Returns a paginated list of entities with dynamic filtering and sorting.

**Query Parameters**

| Parameter  | Type     | Required | Description                |
| ---------- | -------- | -------- | -------------------------- |
| `page`     | `number` | ✅       | Page number (1-based)      |
| `pageSize` | `number` | ✅       | Number of records per page |

**Request Body**

```json
{
  "sort": {
    "version.version": -1,
    "createdAt": -1
  },
  "filters": {
    "version.status": "published"
  }
}
```

> `sort` — use `1` for ascending, `-1` for descending.
> `filters` — pass any field-value pairs to narrow results. Filter by `publishedStatus: "published"` to retrieve only currently usable entities.

**Response**

```json
{
  "responseCode": 200,
  "response": {
    "currentPage": 1,
    "totalPages": 5,
    "totalCount": 48,
    "response": {}
  }
}
```

---

## Request & Response Format

### Response Envelope

Every endpoint returns a `RestResponse` wrapper:

```json
{
  "responseCode": 200,
  "response": {},
  "error": {
    "message": "Human-readable error message",
    "details": "Optional extended detail"
  }
}
```

| Field           | Type     | Always Present | Description                  |
| --------------- | -------- | -------------- | ---------------------------- |
| `responseCode`  | `number` | ✅             | HTTP-style status code       |
| `response`      | any      | ❌             | Payload — present on success |
| `error.message` | `string` | ❌             | Present on failure           |
| `error.details` | `string` | ❌             | Optional extended error info |

### Publish Status & Versioning

`publishedStatus` is a required parameter on both `POST /` and `PUT /{id}`. It controls the versioning behaviour of the entity.

| Status      | Effect on `POST /`                              | Effect on `PUT /{id}`                                               |
| ----------- | ----------------------------------------------- | ------------------------------------------------------------------- |
| `draft`     | Creates entity at version 1, not usable         | Overwrites current draft in place, version unchanged                |
| `published` | Creates entity at version 1, immediately usable | Creates a new version, increments version number, archives previous |

Every entity contains `version` flag:

```json
{
  "responseCode": ...,
  "response": {
     ...,
     "version":{
        "version": <integer-version-number>,
        "recent": <boolean-set-for-currently-active-version>,
        "latest": <boolean-set-for-latest-published-version>,
        "status": <draft-or-published>
     }
  },
  "error": {
   ...
  }
}
```
