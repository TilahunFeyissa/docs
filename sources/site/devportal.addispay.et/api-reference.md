# Source: https://devportal.addispay.et/api-reference

TestUATLivePROD

`   const baseUrl = "https://uat.api.addispay.et" const apiKey = "Your API key"   `

POST`/checkout-api/v1/create-order`stable

# Create an order

Creates a new payment object. After creating, you can make payment through provided unique id.

## Request Body

`redirect_url`String

URL to redirect after successfull payment

`cancel_url`String

callback url that used when the user cancel the payment

`success_url`String

callback url that used when payment is successfull

`error_url`String

callback url that used when there is an error on payment

`order_reason`String

Reason for the order

`currency`String

Currency for the payment

`email`String

Email of the payer

`first_name`String

First name of the payer

`last_name`String

Last name of the payer

`nonce`Stringrequired

Unique identifier for the payment

`order_detail`Objectrequired

You can insert any key value pair in order detail.or you can just use empty object {}

`phone_number`String

Phone number of the payer

`session_expired`String

Session expiration time

`total_amount`Stringrequired

Total amount to be paid

`tx_ref`Stringrequired

Transaction reference, these reference also need to be unique

`message`String

Additional Message regarding the payment

## Response

200 OKsuccess response

for invalid api key

for duplicate request

for Missing API key

### Create an order

JS

Create an order.js