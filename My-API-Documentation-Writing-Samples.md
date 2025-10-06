This is the technical writing portfolio of Matthew Cheatle


# Sample Stripe API Documentation
## Introduction
 -> what is Stripe, What's this API all about? Use this API for finance management of online stores
## How to Connect to the Stripe API
... To connect to thee Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access...

## How to Authenticate to the Stripe API
Go to Stipe and obtain the API key
Stripe API supports the following types of authentication:
- bearer token ....
Example 
`"Authentication: Bearer sk_test_vfddfskfdrfdsksdfazknvew453vc ol4erwt4r433rclk43rl43rlj43l443c4"`

## Requests and Responses of the Stripe API
What are the requests you can use....
What you can expect as a response......

## Functionality
What you can do using the Stripe API?
- Check the balance on a credit card
- ....
### Balance
You can use the balance request to fine out what the available balance on a credit card..

`GET` operation is only possible for this request!
End-point for this operation:

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

- Response Code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "gbp",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "gbp",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"refund_and_dispute_prefunding": {`
        `"available": [`
            `{`
                `"amount": 0,`
                `"currency": "gbp"`
            `}`
        `],`
        `"pending": [`
            `{`
                `"amount": 0,`
                `"currency": "gbp"`
            `}`
        `]`
    `}`
`}`


#### Parameters

- parameter1 - this is when you should use it; type; optional/mandatory; do we have prefixed variables. Enter an example


