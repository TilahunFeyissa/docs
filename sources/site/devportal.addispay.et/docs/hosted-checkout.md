# Source: https://devportal.addispay.et/docs/hosted-checkout

# Hosted Checkout

10 min read

API v1

The Hosted Checkout integration allows you to accept payments by redirecting users to a secure, AddisPay-hosted payment page. This is the simplest way to integrate AddisPay into your application.

## 1\. Prepare Your Constants

Set up your API Key and the appropriate Base URL for your environment.

#### UAT (Testing)

### Constants

JS

Constants.js

#### Production

### Constants

JS

Constants.js

## 2\. Create An Order

To initiate a payment, send a POST request to the `/create-order` endpoint. This will return a `checkout_url` and a `uuid`.

### Create an order

JS

Create an order.js

## 3\. Redirect the User

Once you receive the `checkout_url` and `uuid`, redirect your user to complete the payment using the following pattern:

{checkout\_url}/{uuid}

#### Verify the Payment

After the user is redirected back to your site by redirect url you send in the payload,and you will get callback on success\_url and error\_url based on payment status.