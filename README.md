# BulkFollows API — OpenAPI 3.0 Specification

Machine-readable OpenAPI 3.0 specification for the [BulkFollows API](https://bulkfollows.com/api).

Use this spec to:

- Generate a typed client in any language (openapi-generator, oapi-codegen, autorest, …)
- Build a ChatGPT Custom GPT that talks to the BulkFollows API
- Register BulkFollows as a tool in Claude via MCP or similar frameworks
- Explore the API interactively in Swagger UI, Redoc, or Postman
- Submit to API directories (APIs.guru, RapidAPI, Postman API Network)

## Live specification URL

The canonical, always-up-to-date spec lives at:

> **https://raw.githubusercontent.com/bulkfollows/api-spec/main/openapi.yaml**

Point tooling at this URL and you'll always get the current version.

## Design note — RPC-style API

The BulkFollows API is **RPC-style** rather than REST: every call is a `POST` to the single endpoint `/api/v2`, with the operation chosen by the `action` field in the `application/x-www-form-urlencoded` body. This spec models that pattern using OpenAPI 3.0's `oneOf` + `discriminator` on the `action` property.

In practice:

- 20 request variants (`action` values like `services`, `balance`, `add`, `status`, `cancel`, `refill`, `refill_status`) are described as discriminated subtypes of the request body
- 11 response variants cover every documented response shape
- Errors come back as `{ "error": "<message>" }` — modeled as a shared `ErrorResponse` schema

If your code generator struggles with the discriminator pattern, the plain-language docs at [api-docs](https://github.com/bulkfollows/api-docs) list each endpoint as if it were its own operation.

## Quick checks

Validate the spec locally:

```bash
# Python
pip install openapi-spec-validator
python -c "from openapi_spec_validator import validate_spec; import yaml; validate_spec(yaml.safe_load(open('openapi.yaml')))"

# Node.js
npx @redocly/cli lint openapi.yaml
```

Serve interactive docs:

```bash
npx @redocly/cli preview-docs openapi.yaml
```

## Related repositories

- **API docs (plain language):** https://github.com/bulkfollows/api-docs
- **Python examples:** https://github.com/bulkfollows/api-examples-python
- **Node.js examples:** https://github.com/bulkfollows/api-examples-nodejs
- **Postman collection:** https://github.com/bulkfollows/api-postman-collection

## License

MIT — see [LICENSE](LICENSE).
