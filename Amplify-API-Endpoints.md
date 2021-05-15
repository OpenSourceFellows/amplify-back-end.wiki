EndPoints
-

### Representatives
 - What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/amplify/{zipcode}
 - What you get: 
    - Returns a List of JSON objects with Representative information.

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

### Campaigns
 - What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/amplify
 - What you get: 
    - Returns a List of JSON object with Campaign information.

```json
{
	"id": 1,
        "name_of_org": "M4BL",
	"name": "The Breathe Act",
	"cause": "Civic Rights",
	"type": "Grant",
	"page_url": "www.thebreatheact.org",
	"letters_counter": 0
};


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