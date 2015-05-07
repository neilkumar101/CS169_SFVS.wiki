# Payments
Payments are currently implemented using PayPal. This can be changed later by simply changing the payment controller.

## Sandbox vs Production
For development purposes, payments use PayPal's sandbox. Before pushing to production, this needs to be changed. It is a very simple change in the configuration (simply using "paypal.com" instead of "sandbox.paypal.com").

## To-do
Move the hard-coded email address (account), business name, PayPal URL (sandbox.paypal.com) to "secrets.yml" so that it can easily be changed and automatically switched in production/dev/testing.

