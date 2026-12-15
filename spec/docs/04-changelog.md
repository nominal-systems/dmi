# Changelog

### Unreleased
- Corrected [Error](https://nominal.stoplight.io/docs/dmi/types/error) to the body the API sends: the list of messages is `errors` (`array[string]`), not `error`; `message` is always a string; `requestPayload` is removed, as the API never sent it. The shared `400`, `401`, `403`, `404` and `409` examples now show that body.
- Added `400`, `502` and `504` responses to the List provider devices endpoint (`GET /providers/{providerId}/devices`), and corrected its `404`: the integration was not found, or is not the provider's.
- Added the Start and Stop a diagnostic provider integration endpoints (`POST /integrations/{integrationId}/start` and `/stop`), so an organization can start an integration it created, and stop it, with its API key.
- Added a `409` response to the Cancel an order endpoint (`DELETE /orders/{orderId}`), and replaced the one on the Cancel a specific test endpoint (`DELETE /orders/{orderId}/tests/{testCode}`): the order's provider reports that it does not support the cancel, and `errors` holds `CANCELLATION_NOT_SUPPORTED`. Such a refusal used to be answered `400`. The test endpoint's `409` was documented as "Test code not in order", which the API does not answer.
- `report:created` no longer carries the report's attachments inline (`report.presentedFrom` in the payload; `report:updated` already left them out). Fetch them from `GET /reports/{reportId}/presentedForm`. Requisition manifests (`report.order.manifest`) still arrive inline.
- Documented the [Event](https://nominal.stoplight.io/docs/dmi/schemas/event) fields already sent but missing from the schema: `namespace`, `providerId`, `practiceId`, `accessionId`, and `context.republish` on `report:updated` events an admin republishes. Corrected the event identifier to `_id` (a MongoDB ObjectId, not a uuid `id`) and `required` to list `createdAt` instead of `time`.

### 1.0.10
- Added [Get a provider service by code](https://nominal.stoplight.io/docs/dmi/api/operations/get-a-provider-service) endpoint to find a specific provider service by code. 

### 1.0.9
- Added `requestPayload` to [Error](https://nominal.stoplight.io/docs/dmi/types/error) response object.
- Added Heska provider page

### 1.0.8
- Added [Get the manifest for an order](https://nominal.stoplight.io/docs/dmi/api/operations/get-a-order-manifest) endpoint. 
- Added default value for `autoSubmitOrder` parameter to the [Create an Order](https://nominal.stoplight.io/docs/dmi/api/operations/create-a-order) endpoint.
