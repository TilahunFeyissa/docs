# Source: https://devportal.addispay.et/docs/custom-checkout

# Custom Checkout

10 min read

API v1

The Custom Checkout integration allows you to accept payments by your own checkout page. This guide will walk you through the steps to set up a custom checkout using AddisPay's API.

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

## 3\. Initilate Payment

based on the response from create order and by adding additional parameters proceed to initiate payment

### Initiate Payment

JS

Initiate Payment.js

#### Verify the Payment

After the user is redirected back to your site by redirect url you send in the payload,and you will get callback on success\_url and error\_url based on payment status.