# Test Plan

## Objective

Exercise REST request construction and verify status codes, response media type, response bodies, and selected fields through Postman assertions.

## Scope

- GET and query parameters
- POST and PUT JSON bodies
- DELETE identifiers
- Positive response checks
- Negative scenarios for invalid identifiers, missing required fields, malformed data, unknown resources, and authorization errors

## Demo target

The runnable collection targets Postman Echo at `https://postman-echo.com`. Echo reflects request details; it is not a domain API and does not provide persistent CRUD or application-specific validation.

The invalid-ID and missing-field demo requests assert only that values were sent and echoed. They do not assert that an application rejects them. Run API-specific CSV cases against a real API to verify expected error behavior.

## Preconditions

- Postman is available.
- The selected API is reachable.
- For target API testing, documented endpoint behavior and safe test data are available.
- Do not commit production credentials, personal data, or secrets.

## Execution approach

Import the collection and environment, run requests, review assertions, and record actual status and response details in `execution-log.csv`. Reproduce failures before filing defects; include expected/actual results and sanitized evidence.

## Entry criteria

- API base URL and endpoint contract are known.
- Authentication and safe test data are configured.
- Expected statuses and response fields are documented.

## Exit criteria

- Each in-scope case has an execution status and actual result.
- Reproducible deviations have a linked defect or documented triage.
- Untested or blocked cases include a reason.
