This is the tech writing portfolio of Sebastian Rodrigues.

# Stripe APIs
## Introduction
What is Stripe and what it is used for
## How to connect
- To connect to the Stripe API, use the Stripe API base url
- Use registered acct on Stripe to get full access
## How to authenticate to Stripe API
1. Go to Stripe developer site
2. Obtain API key
Stripe API supports following authorization:
* Bearer auth
* Basic auth
## Request and Response of Stripe API
* Requests u can use
* Response u get

### Balance
You can use the balance API to check balance in credit card.

Get operation is possible only for this request.
Endpoint: `{{baseUrl}}/v1/balance`

Responses will return standard codes.
Response Code: `200 OK`

### Response:
```json
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "eur",
            "source_types": {
                "card": 0
            }
        }
    ]
}
```

#### Parameters:
`parameter1`: This is where and how you can use parameter with example.
