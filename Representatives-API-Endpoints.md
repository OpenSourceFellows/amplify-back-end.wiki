EndPoints
-

### Representatives
 - What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/representatives/{zipcode}
    - Examples of zipcode would be 92107-1234, or 92107. 
 - What you get: 
    - Returns a List of JSON objects with Representative information based on zip code.

```json
{
        "name": "",
        "title": "",
        "city": "",
        "state":"",
        "mail":"",
        "twitter":"",
        "facebook":"",
        "contactPage": "",
        "photoUrl":"",
}
```

 - Example Implementation:

### Campaigns - Deprecated refer to [Campaign Endpoint](https://github.com/Ally-Guide/amplify-back-end/wiki/Campaign-API-Endpoints)
 - What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/amplify
 - What you get: 
    - Returns a List of JSON object with Campaign information.

```json

{ 
       "id": 1, 
       "organization": "M4BL", 
       "name": "The Breath Act", 
       "cause": "Civic Rights", 
       "type": "Grant", 
       "page_url": "www.thebreatheact.org", 
       "letters_sent": 0}
};


```

 - Example Implementation: