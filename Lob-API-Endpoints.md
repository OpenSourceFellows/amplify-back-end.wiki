This API integrates with the Lob [Letters API](https://docs.lob.com/#tag/Letters). Amplify does not store this data.

## Access a single letter template

Retrieve a template used for creating letters for a campaign.

### GET
 
#### Syntax

`GET /api/lob/templates/:templateId`

:warning: The previous syntax (`/api/lob/:templateId`) has been deprecated and is no longer valid.
 
Example query: `https://murmuring-headland-63935.herokuapp.com/api/lob/templates/1234`

#### Returns

List of JSON objects. 

Note that multiple versions of the same template may be returned. To ensure you are using the most current template, reference the ID of the `published_version`. 

```json
{
  "id": "tmpl_c94e83ca2cd5121",
  "description": "Test Template",
  "versions": [
    {
      "id": "vrsn_362184d96d9b0c9",
      "description": "Test Template",
      "html": "<html>HTML for {{name}}</html>",
      "date_created": "2017-11-07T22:56:10.962Z",
      "date_modified": "2017-11-07T22:56:10.962Z",
      "object": "version"
    }
  ],
  "published_version": {
    "id": "vrsn_362184d96d9b0c9",
    "description": "Test Template",
    "html": "<html>HTML for {{name}}</html>",
    "date_created": "2017-11-07T22:56:10.962Z",
    "date_modified": "2017-11-07T22:56:10.962Z",
    "object": "version"
  },
  "metadata": {},
  "date_created": "2017-11-07T22:56:10.962Z",
  "date_modified": "2017-11-07T22:56:10.962Z",
  "object": "template"
}
```

## Verify a mailing address

Evaluates a single `address` object to determine if it is a valid, deliverable, residential address within the United States.

### POST

#### Syntax

`api/lob/addressVerification`

Sample query: `https://murmuring-headland-63935.herokuapp.com/api/lob/addressVerification`

Sample body:

```json
{"line1":"123 Street Name","line2":null,"city":"SomeCity","state":"CA","zip":"12345-6789"}
````

#### Returns

* Success: `Status 200`. The address is valid as written.
* Success: `Status 200`. The address is valid, but there is a `warning`, and a `revisedAddress` object. Example: The address is deliverable, but suite number "300" does not exist.
* Fail: `Status 400`. The address is invalid. Example: The zip code is only 4 digits.
* Fail: `Status 400`. The address is not deliverable. Non-residential addresses, PO boxes, and addresses in Puerto Rico are not supported.