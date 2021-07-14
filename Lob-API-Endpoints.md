### Lob
**GET:**
 
- What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/lob/templates/{template_id}
 - What you get: 
    - Returns a single JSON object from the Lob API with letter information using a `template_id` as a search key
    - Please note that publish version should be used as multiple letter versions are returned.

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
**POST:**

- What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/lob/addressVerification
 - What you get: 
    - Status 200 for successful address verification with potential `warning` and a `revisedAddress` object
    - Status 400 Error with error message