# Wheel the World — Accessibility Data Catalog API

A REST API that gives third-party partners access to Wheel the World's catalog of accessibility information.

**Base URL:** `https://api.wheeltheworld.com/public-api`

> **Beta notice:** This API is currently in beta. Endpoints, parameters, and response schemas may change at any time without prior notice. Backwards compatibility is not guaranteed until a stable release is announced.

---

## Getting Access

Access to the API is granted on request. To obtain credentials reach out to our customer service team to get registered as a REST API Client.

You receive an **API key** and a **shared secret**. Keep the shared secret on your servers: never expose it in client-side code or public repositories. Wheel the World reserves the right to rotate or revoke credentials at any time.

---

## Authentication

Every request must include a signed `Authorization` header:

```
Authorization: SIGN apikey=<api_key>,signature=<signature>,timestamp=<timestamp>
```

- `timestamp` is the current Unix time in seconds (UTC).
- `signature` is the lowercase hex SHA-512 digest of `api_key + shared_secret + timestamp`, concatenated with no separator.

A signature is valid for 30 seconds, so compute a new one for each request and keep your clock in sync. Requests with a missing, invalid or expired signature receive a `401 Unauthorized` response. Code examples are in [`openapi.yaml`](./openapi.yaml).

---

## Endpoints

| Method and path | What it returns |
| --- | --- |
| `GET /listings` | A reference to every listing: ID, type, last update and whether it was deleted. `?updatedAfter=<ISO 8601 date-time>` returns only the listings updated after that moment, deleted ones included. Paginated with `limit` (1–1000, default 1000) and `offset`; the response's `pagination.total` says how many match. |
| `POST /listings/content` | The accessibility content (compliances and information) of up to 100 listings per request, named in the JSON body as `{ "listings": [{ "listingId", "listingType" }] }`. |

To keep a copy of the catalog in sync, fetch every reference once, then poll `GET /listings?updatedAfter=<your last sync>` and fetch the content of what changed.

---

## Rate Limits

Each API key may make up to **60 requests per minute**, across all endpoints. Successful and `429` responses carry `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset` (seconds until the window ends). A request over the limit receives `429 Too Many Requests` with a `Retry-After` header, in seconds. If your integration needs more, contact our customer service team.

---

## API Reference

The full specification — endpoints, request parameters, response schemas, and error codes — is defined in [`openapi.yaml`](./openapi.yaml).

Import it into any OpenAPI-compatible tool (e.g. [Swagger UI](https://swagger.io/tools/swagger-ui/)) to explore and test the API.
