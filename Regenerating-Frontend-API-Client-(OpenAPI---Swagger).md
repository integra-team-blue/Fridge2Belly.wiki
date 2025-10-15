## Prerequisites

* Node.js >= 16

* npm

* Backend running (optional) or openapi.json in the repo

## Commands

### Install generator (one-time):

> npm install

## Regenerate API client:

* Using backend:

>npm run generate:api


* Using local openapi.json:

> npm run generate:api:local

## Integration

* Generated code is in src/app/api.

* Do not edit generated files. For extensions, create adapters in src/app/services/*.

## Debug

* If generation fails, check that http://localhost:8080/v3/api-docs is accessible.

* If a method name differs, check src/app/api/api/* for the correct name.