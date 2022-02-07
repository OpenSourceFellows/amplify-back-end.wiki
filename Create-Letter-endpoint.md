1. POST to '/createLetter' with these vars (description, to, from, template_id, charge) in the request body,

`description`: anythiny string that is relevant about the letter being sent,
`to`: is an address object with following shape,

```
{
name: 'Amy',
line1: 'Address line 1',
line2: 'Address line 2',
city: 'San Francisco',
state: 'CA',
zip: '94101'
}
```

`from`: is an object with the following shape,

```
{
address_id: Pass the `address_id` returned from the create Address endpoint (should be an integer)
}
```


`template_id`: Pass the lob `template_id` created for the letter,
`charge`: Pass in the charge that was created by the user