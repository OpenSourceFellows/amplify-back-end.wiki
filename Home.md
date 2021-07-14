# Documentation for the Back End Resources for Ally Guide.

## Usage

Endpoints resources location on Side Bar. Brief details about usage are below.

### Representatives

[API Reference](Representatives-API-Endpoints)

Endpoints to retrieve public information about government representatives via the Google Civic API.

| HTTP Verb and API URL | Description |
|---|---|
| `GET /api/representatives/:zipCode` | Returns list of Representatives based on `zipCode` path parameter. |


### Campaigns

[API Reference](Campaigns-API-Endpoints)

Endpoints to retrieve (and create) internal information about campaigns being supported by ProgramEquity.

| HTTP Verb and API URL | Description |
|---|---|
| `GET /api/campaigns` | Returns list of Campaigns |
| `GET /api/campaigns/:campaignId` | Returns a single campaign object based on `campaignId` path parameter. |
| `POST /api/campaigns` | Provides ability to integrate and submit data to the `campaigns` database table.<br />:warning: **NOT YET IMPLEMENTED!** :warning: |

### Lob

[API Reference](Lob-API-Endpoints)

Endpoints to validate constituent/volunteer residential addresses and send physical letters/postcards via the Lob API.

| HTTP Verb and API URL | Description |
|---|---|
| `GET /api/lob/templates/:templateId` | Returns a single Letter Template object for a campaign based on `templateId` path parameter.<br />:warning: **Deprecated former URL:** `GET /api/lob/:templateId` :warning: |
| `POST /api/lob/addressVerification` | Verifies if a single Address object is considered a valid, deliverable, residential address within the United Status.<br />Expected `POST` body example:<br />```{"line1":"123 Street Name","line2":null,"city":"SomeCity","state":"CA","zip":"12345-6789"}``` |

### Letter Versions

[API Reference](Letter_Versions-API-Endpoints)

Endpoints related to the letters uploaded per campaign into Lob.

| HTTP Verb and API URL | Description |
|---|---|
| `GET /api/letter_versions/:campaignId` | Provides ability to retrieve data from `letter_versions` database based on the associated `campaignId` path parameter. For example, `display_letter` uses it to return a Lob HTML object. |
| `GET /api/letter_versions/???` | Returns a single Letter object based on some parameter.<br />:warning: **NOT YET IMPLEMENTED!** :warning: |
| `POST /api/letter_versions/???` | Provides ability to integrate and submit data to the `letter_versions` database table.<br />:warning: **NOT YET IMPLEMENTED!** :warning: |

### Volunteers

[API Reference](Volunteers-API-Endpoints)

Endpoints related to constituents/volunteers.

| HTTP Verb and API URL | Description |
|---|---|
| `GET /api/volunteers/:volunteerId` | Returns a single Volunteer object based on the `volunteerId` path parameter.<br />:warning: **NOT YET IMPLEMENTED!** :warning: |
| `POST /api/volunteers/???` | Provides ability to integrate and submit data to the `volunteers` database table.<br />:warning: **NOT YET IMPLEMENTED!** :warning: |
