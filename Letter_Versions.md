### Letter_Versions
**GET:**
 
- What you call:
    - https://murmuring-headland-63935.herokuapp.com/api/Letter_Versions/{campaign_id}
 - What you get: 
    - Returns a list of JSON object with information about letter versions using a `campaign_id` as a search key

```json

[
{"id":1,"template_id":"tmpl_1057bb6f50f81fb ","campaign_id":1,"office_division":"Federal","state":null,"county":null,"municipality":null},
{"id":2,"template_id":"tmpl_1057bb6j23k81fg","campaign_id":1,"office_division":"State","state":"California","county":null,"municipality":null},
{"id":3,"template_id":"tmpl_1057bb322qwj2f","campaign_id":1,"office_division":"County","state":"California","county":null,"municipality":null}
]


```