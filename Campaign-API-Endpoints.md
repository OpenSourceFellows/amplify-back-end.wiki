### Campaigns
**GET:**
 
- What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/campaigns/{id}
 - What you get: 
    - Returns a JSON object with information for a single Campaign.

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

 **POST:**
 
- What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/campaigns
 - What you get: 
    - Returns a Array of JSON object with information for each campaign.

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