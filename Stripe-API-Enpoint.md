Follow the steps in the following order

1. Create a Payment Intent
Request:
Call the `/create-payment-intent` endpoint in POST and send a `donationAmount` variable in the body.

Response:
The API will send back a `clientSecret`.

2a. Use the client secret in the stripe UI package to create the transaction.
2b. The stripe UI package will return a response with the created transaction.

3. Use the above transaction response and pass it to the `/create-transaction` endpoint in POST. (This step exists so that we record the transaction on our DB.)

4. Show the user the corresponding success message on the UI.