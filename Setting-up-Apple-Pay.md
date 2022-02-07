For setting up the UI follow all the steps on page https://stripe.com/docs/stripe-js/elements/payment-request-button?html-or-react=react#react-create-payment, for, 
1. adding the stripe package to the UI,
2. checking if the user has a payment method on the device,
3. rendering the ApplePay Button.


## **Additional notes:**
For step 4:
Call the `/create-payment-intent` API endpoint with the user's `donationAmount` and get the `clientSecret` back.

For step 5:

Use the `clientSecret` and follow the remaining steps on page https://stripe.com/docs/stripe-js/elements/payment-request-button?html-or-react=react#react-create-payment