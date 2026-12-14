# REST API Testing Using Postman

A Postman portfolio project for REST request setup and response assertions across GET, POST, PUT, and DELETE.

## Contents

- postman/REST-API-Testing.postman_collection.json: six runnable requests with Post-response assertions.
- postman/REST-API-Testing.postman_environment.json: public demo base URL and item identifier.
- test-cases/test-cases.csv: positive and negative API scenarios.
- docs/test-plan.md: scope and execution guidance.
- docs/execution-log.csv: blank log for actual run results.
- defects/: defect report and tracking templates.

## Demo API and limitations

The runnable collection uses [Postman Echo](https://learning.postman.com/latest-v-12/docs/reference/developer-resources/echo-api), which returns details of the request it receives. It demonstrates HTTP methods, payloads, status checks, and field assertions.

Echo is not an e-commerce or business API. It does not create, update, or delete persistent records, or validate application-specific fields and IDs. The negative demo requests only verify that an invalid ID or incomplete body was sent and echoed. Use the API-specific cases in the CSV against a real target API to verify 400/401/403/404 behavior.

No execution results or defects are claimed. Collection assertions are prepared for execution; API-specific cases and the execution log remain unfilled until run against a target API.

## Run the collection

1. In Postman, select Import and import the collection and environment JSON from postman/.
2. Select the REST API Testing - Postman Echo environment.
3. Run the collection; the Echo base URL is configured and requires no credentials.
4. Review HTTP status and response field assertions in Postman.
5. For a real API, replace the base URL, endpoint paths, payloads, and expected responses.
6. Record actual results and evidence in docs/execution-log.csv. File only reproducible defects.

## Tools

- Postman
- Postman Echo public demo API
- Google Sheets or Excel for CSV files

## Structure

    README.md
    defects/defect-log.csv
    defects/defect-report-template.md
    docs/execution-log.csv
    docs/test-plan.md
    postman/REST-API-Testing.postman_collection.json
    postman/REST-API-Testing.postman_environment.json
    test-cases/test-cases.csv
