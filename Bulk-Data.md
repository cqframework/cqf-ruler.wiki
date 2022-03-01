The [Bulk Data Export API](https://github.com/smart-on-fhir/fhir-bulk-data-docs/blob/master/export.md) provides a way to asynchronously request large caches of data from a FHIR server.

## Usage

The bulk data export API has the following steps:

1. [Kick-off Request](https://github.com/smart-on-fhir/fhir-bulk-data-docs/blob/master/export.md#bulk-data-kick-off-request) initiates an asynchronous process to generate the requested set of data.

1. [Status Request](https://github.com/smart-on-fhir/fhir-bulk-data-docs/blob/master/export.md#bulk-data-status-request) provides a mechanism for the user to poll the server's status.

1. [File Request](https://github.com/smart-on-fhir/fhir-bulk-data-docs/blob/master/export.md#file-request) is handled by selecting the links provided in the Complete Status response body, which will download the exported data.

To export data for all patients: `{base}/Patient/$export`

To export data for a group of patients: `{base}/Group/{id}/$export`

TODO: Link to test in test suite repo once finished
