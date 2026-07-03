# Source: https://devportal.addispay.et/docs/get-started/quick-start

# Quick Start Guide

8 min read

API v1

Get up and running with AddisPay in minutes. This guide walks you through everything you need to start accepting payments.

1

## Sign Up and Obtain API Credentials

The first step is to set up your AddisPay merchant account and obtain the necessary credentials for integration.

- 1
 
 **Go to the AddisPay Website:** Visit [www.addispay.et](https://www.addispay.et) and navigate to the signup section.![dashboard page](https://devportal.addispay.et/assets/img/getstarted/goto.png)
 
- 2
 
 **Sign Up for an Account:** Provide your email address, company details, and contact information to create a merchant account.![dashboard page](https://devportal.addispay.et/assets/img/getstarted/signup.png)
 
- 3
 
 **Log in to Merchant Dashboard:** Access your account via the UAT dashboard at [www.uat.dashboard.addispay.et](https://uat.dashboard.addispay.et) .![dashboard page](https://devportal.addispay.et/assets/img/getstarted/login.png)
 
- 4
 
 **Navigate to API Section:** Within the dashboard, go to the "API Section" or "Developer Settings" to manage your credentials.
 

#### Secure Your Credentials

Always store your API keys securely, as they grant access to sensitive account functions. Never share your secret keys or commit them to version control.

![dashboard page](https://devportal.addispay.et/assets/img/getstarted/api.png)

2

## Choose Integration Method

AddisPay offers two primary ways to process payments based on your needs:

#### Direct API Integration

Merchant handles the entire checkout process within their own system, providing full control over the UI and user experience.

#### Hosted Checkout

User is redirected to AddisPay's hosted page to complete payment, simplifying integration and security requirements.

3

## Integration Process

Follow the specific guides in the Integration Guide section to implement the payment functionality into your system.

[View Hosted Guide](https://devportal.addispay.et/docs/hosted-checkout) [View Custom Guide](https://devportal.addispay.et/docs/custom-checkout)

4

## Test Transactions

Before going live, use the sandbox/test environment provided by AddisPay to ensure payments are processed correctly and error handling is functioning as expected. Access the sandbox at [uat.api.addispay.et](https://uat.api.addispay.et)

5

## Go Live

1. Complete your business profile and submit a request for production access through the dashboard.
2. Wait for the AddisPay admin team to review and approve your submission.
3. Once approved, switch your API endpoints and credentials from the UAT environment to the Production environment.

### Ready to integrate?

Now that you have your credentials and chosen your integration method, you can start building your payment flow.

[Explore API Reference](https://devportal.addispay.et/api-reference)