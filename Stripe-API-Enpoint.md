**backend test env vars:**

STRIPE_SECRET_KEY: sk_test_51IravfFqipIA40A3FOW6EzlXlJiXjL9V0FXKfb9n7cxh25Ww9QMA9aWwCzTSQscBOQFcB7s1TI6UCtW1JG83Hz1z000Sg2vSIr

**frontend test env vars**

Use this publishable key, `pk_test_51IravfFqipIA40A3SI50i113zqo0M0Smy1hNa59eEYl15AbdCBhHQC4qd1lhxkgAYXyoFGkeZGDg4vYB8P76N7GW00bI6nvygJ`

**Follow the steps in the following order**

1. Create a Payment Intent
Request:
Call the `/create-payment-intent` endpoint in POST and send a `donationAmount` variable in the body.

Response:
The API will send back a `clientSecret`.

2. Use the client secret in the stripe UI package to create the transaction.
3. The stripe UI package will return a response with the created transaction.

4. Use the above transaction response and pass it to the `/create-transaction` endpoint in POST. (This step exists so that we record the transaction on our DB.)

5. Show the user the corresponding success message on the UI.

