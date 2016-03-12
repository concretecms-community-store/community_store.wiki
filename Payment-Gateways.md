The Community Store add-on includes a basic 'Invoice' payment method.
Additional payment methods can be installed as separate add-ons.

Currently available:

## Stripe - https://stripe.com
This add-on is available from https://github.com/concrete5-community-store/community_store_stripe
The add-on supports two different ways of presenting a credit card form; a traditional on page form, as well as Stripe's checkout overlay - https://stripe.com/checkout.

## PayPal Standard - needs testing
This add-on is available from https://github.com/concrete5-community-store/community_store_paypal_standard
This method is where a customer will temporarily visit paypal to make a payment and is redirect back to the store afterward.

## Developing additional gateways

The Stripe add-on is suggested as a good starting point to create a new payment method. The credit card form included in this add-on is generic and not specific to Stripe.

If you develop an additional gateway, please consider adding this to the broader Community Store organisation on github.

It is suggested that Ominpay be used to assist with developing gateways, as has been done with Stripe add-on.
Omnipay already supports a long list of payment gateways, with there often being only small differences between them.

It is **strongly** recommended that you aim to develop payment methods through gateways that support token or direct posting mechanisms. Payment methods that require credit card data to be passed through the webserver itself required a higher level of PCI compliance and is therefore discouraged. 

