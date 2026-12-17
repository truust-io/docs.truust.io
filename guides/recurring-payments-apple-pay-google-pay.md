---
title: 'Recurring Payments with Apple Pay and Google Pay'
---

> Set up recurring payments using Apple Pay and Google Pay as the payment method through the Truust API.

---

## Overview

This guide walks you through the full integration to accept a first payment via Apple Pay or Google Pay and then charge the customer automatically on a recurring basis, without requiring further interaction.

The flow consists of:

1. Creating an initial order with recurring metadata
2. Creating a payin with Apple Pay or Google Pay
3. Displaying the payment button to the customer
4. Handling the payment confirmation
5. Retrieving the subscription identifier and card token

Once the initial payment is set up, the guide also covers:

- [Charging Recurring Payments](#charging-recurring-payments) — how to process subsequent charges automatically
- [Custom Payment Button](#custom-payment-button) — how to render the Apple Pay or Google Pay button in your own UI

## Prerequisites

- A Truust account with an active Redsys gateway that supports Apple Pay and/or Google Pay.
- Apple Pay and/or Google Pay enabled in your Truust account settings.
- A valid API token (see [Authentication](/developers)).

---

## Step 1: Create the Initial Order

Create an order using `POST /2.0/orders` with the recurring metadata fields. The following example shows the minimum required parameters:

```bash
curl -X POST {{endpoint}}/2.0/orders \
  -H "Authorization: Bearer {token}" \
  -H "Accept: application/json" \
  -d buyer_id={buyer_id} \
  -d auto_settle=1 \
  -d name="Monthly Subscription" \
  -d value=9.99 \
  -d "metadata[recurring_type]=cof" \
  -d "metadata[recurring_sca]=mit"
```

| Parameter | Required | Description |
|---|---|---|
| `buyer_id` | Yes | The customer ID of the buyer |
| `auto_settle` | Yes | Must be `1` |
| `name` | Yes | Order name (max 120 chars) |
| `value` | Yes | Amount to charge |
| `metadata[recurring_type]` | Yes | Set to `cof` (Credential on File) |
| `metadata[recurring_sca]` | Yes | Set to `mit` (Merchant Initiated Transaction) |
| `buyer_confirmed_url` | No | URL to redirect the customer after a successful payment |
| `buyer_denied_url` | No | URL to redirect the customer after a failed payment |

<Note>
The `recurring_type` and `recurring_sca` metadata fields tell the payment gateway that this is the initial transaction of a recurring series and that future charges will be merchant-initiated.
</Note>

---

## Step 2: Create the Payin

Create a payin using `POST /2.0/payins` with the Apple Pay or Google Pay type:

```bash
curl -X POST {{endpoint}}/2.0/payins \
  -H "Authorization: Bearer {token}" \
  -H "Accept: application/json" \
  -d order_id={order_id} \
  -d type=REDSYS_APPLE_PAY \
  -d save_card=1
```

| Parameter | Required | Description |
|---|---|---|
| `order_id` | Yes | The order ID from Step 1 |
| `type` | Yes | `REDSYS_APPLE_PAY` or `REDSYS_GOOGLE_PAY` |
| `save_card` | Yes | Must be `1` to tokenize the card for future charges |

The response will include a `direct_link` that you will use in the next step to display the payment button to the customer.

```json
{
  "data": {
    "id": 20212799,
    "self": "/2.0/payins/20212799",
    "type": "REDSYS_APPLE_PAY",
    "status": "CREATED",
    "subscription_id": "S",
    "direct_link": "https://{{endpoint}}/direct/ydq9GxJA208W1mgpw...",
    "connections": {
      "order": "/2.0/orders/{order_id}",
      "card": "/2.0/cards/{card_hash}"
    }
  }
}
```

---

## Step 3: Display the Payment Button

Load the `direct_link` from the previous step in an iframe or redirect the customer to it. Truust will render the Apple Pay or Google Pay button automatically.

If the customer's device does not support the selected payment method, Truust will display a message indicating that the payment method is not available.

### Detecting Apple Pay Availability (Optional)

If you want to conditionally show the Apple Pay option in your UI before loading the iframe, you can check for device compatibility on web:

```javascript
if (window.ApplePaySession) {
  var canMakePayments = ApplePaySession.canMakePayments();
  if (canMakePayments) {
    // Apple Pay is available — show the option
  }
} else {
  // Apple Pay is not available on this device
}
```

<Note>
Google Pay availability depends on the device and browser. On Android devices with Chrome, Google Pay is generally available. The Truust checkout will handle the detection automatically when using `REDSYS_GOOGLE_PAY`.
</Note>

Once the customer taps the payment button, the Apple Pay or Google Pay payment sheet will be presented:

![Apple Pay Checkout](/assets/apple-pay-checkout.png)

After the customer authorizes the payment, they will be redirected to the `buyer_confirmed_url` or `buyer_denied_url` that you set when creating the order.

<Note>
If you prefer to render the Apple Pay or Google Pay button yourself instead of using the Truust-hosted checkout, see the [Custom Payment Button](#custom-payment-button) section below.
</Note>

---

## Step 4: Handle the Payment Confirmation

When the payment is completed, Truust will send a webhook to your configured endpoint. You can use either of these events:

- **`PayinConfirmed`**: Triggered when the payin is confirmed.
- **`EscrowPublished`**: Triggered when the order is published (payment completed). This event includes the full order and payin details.

### EscrowPublished Webhook Payload (simplified)

The following is a simplified version of the payload showing the most relevant fields. The actual webhook includes additional order and payin details.

```json
{
  "escrow": {
    "id": "7654321",
    "name": "Order Name",
    "amount": 9.99,
    "currency": "EUR",
    "status": "PUBLISHED",
    "metadata": { ... },
    "auto_settled": "1"
  },
  "platform": "your-platform",
  "payin": {
    "id": 1234567,
    "reference_id": "XXXXXXXXX",
    "escrow_id": 7654321,
    "card_id": 1234567,
    "type": "REDSYS_APPLE_PAY",
    "status": "CONFIRMED",
    "save_card": 1,
    "provider": {
      "Ds_Amount": "999",
      "Ds_Currency": "978",
      "Ds_Order": "XXXXXXXXX",
      "Ds_MerchantCode": "XXXXXXXXX",
      "Ds_Response": "0000",
      "Ds_AuthorisationCode": "XXXXXX",
      "Ds_SecurePayment": "1",
      "Ds_CardNumber": "407980******7842",
      "Ds_ExpiryDate": "3111",
      "Ds_Merchant_Identifier": "a1b2c3d4e5f6..."
    },
    "card": {
      "id": 1234567,
      "name": "407980******7842",
      "payin_type": "REDSYS_APPLE_PAY"
    }
  }
}
```

<Warning>
If you are currently subscribed to the `PayinEPGConfirmed` event, note that this event is **not triggered** for Apple Pay and Google Pay payins. You must use `PayinConfirmed` or `EscrowPublished` instead.
</Warning>

---

## Step 5: Retrieve the Subscription Identifier and Card

Once the first payment is confirmed, you need to store two values from the payin for future recurring charges:

### Subscription Identifier

Retrieve the `Ds_Merchant_Identifier` from the `provider` object of the confirmed payin. This value acts as the recurring subscription reference for Redsys.

You can obtain it from:
- The webhook payload (see Step 4)
- The API by calling `GET /2.0/payins/{payin_id}`

```json
{
  "data": {
    "id": 1234567,
    "type": "REDSYS_APPLE_PAY",
    "status": "CONFIRMED",
    "provider": {
      "Ds_Merchant_Identifier": "a1b2c3d4e5f6..."
    }
  }
}
```

### Card ID

Retrieve the `card_id` from the webhook payload (available as `payin.card_id`) or from the API response when viewing the payin. This is the tokenized card that will be used for subsequent charges.

From the webhook payload:
```json
{
  "payin": {
    "card_id": 1234567
  }
}
```

From the API (`GET /2.0/payins/{payin_id}`):
```json
{
  "data": {
    "connections": {
      "card": "/2.0/cards/{card_hash}"
    }
  }
}
```

<Warning>
Make sure to store both the `Ds_Merchant_Identifier` and the `card_id` — you will need them to create recurring charges.
</Warning>

---

## Charging Recurring Payments

Once you have the `Ds_Merchant_Identifier` and `card_id` from the initial payment, you can charge the customer on a recurring basis without any further interaction from them.

### 1. Create a new Order with the recurring identifier

```bash
curl -X POST {{endpoint}}/2.0/orders \
  -H "Authorization: Bearer {token}" \
  -H "Accept: application/json" \
  -d buyer_id={buyer_id} \
  -d auto_settle=1 \
  -d name="Monthly Subscription - March 2026" \
  -d value=9.99 \
  -d "metadata[recurring_type]=cof" \
  -d "metadata[recurring_sca]=mit" \
  -d "metadata[recurring_id]={Ds_Merchant_Identifier}"
```

The key difference from the initial order is the `metadata[recurring_id]` parameter, which must contain the `Ds_Merchant_Identifier` value obtained in Step 5.

### 2. Create the Payin with the stored card

```bash
curl -X POST {{endpoint}}/2.0/payins \
  -H "Authorization: Bearer {token}" \
  -H "Accept: application/json" \
  -d order_id={order_id} \
  -d type=REDSYS_APPLE_PAY \
  -d card_id={card_id}
```

### 3. Execute the payment

Make a `POST` request to the `direct_link` returned by the payin to trigger the charge:

```bash
curl -X POST {direct_link}
```

Since the card is already tokenized and this is a merchant-initiated transaction, the payment will be processed automatically without requiring the customer to authenticate again.

The same webhook events (`PayinConfirmed` and `EscrowPublished`) will be triggered when the recurring payment is confirmed.

<Note>
Use the same `type` (`REDSYS_APPLE_PAY` or `REDSYS_GOOGLE_PAY`) that was used in the initial payment.
</Note>

---

## Custom Payment Button

If you want to render the Apple Pay or Google Pay button in your own UI instead of using the Truust-hosted checkout via iframe, you can obtain the payment token yourself and send it directly to Truust.

### Flow

1. Follow **Step 1** and **Step 2** as described above to create the order and payin.
2. Render the Apple Pay or Google Pay button in your application using the corresponding SDK ([Apple Pay JS](https://developer.apple.com/documentation/apple_pay_on_the_web) or [Google Pay API](https://developers.google.com/pay/api)).
3. When the customer authorizes the payment, you will receive a payment token from Apple or Google.
4. Send the token to Truust by making a `POST` request to the `direct_link` with the token parameter:

**For Apple Pay:**

```bash
curl -X POST {direct_link} \
  -H "Content-Type: application/json" \
  -d '{"apple_token": "{payment_data}"}'
```

The `apple_token` parameter must contain the **`paymentData` object** from the Apple Pay token, i.e. `event.payment.token.paymentData` from the `onpaymentauthorized` event, serialized as a JSON string. Send it exactly as Apple returns it; do not Base64-encode it or alter its structure.

The `paymentData` object has the following structure:

```json
{
  "data": "CZOOPbi/R7UBdW3as7T…0YYWuQ1iZhvtjAfx+A==",
  "signature": "MIAGCSqGSIb3DQEHAqCA…3gAtcDwfdZIAAAAAAAA=",
  "header": {
    "publicKeyHash": "i4BsP3h7AdaM3DU30UA2pucLcPYT1J9bAj3gi8eAOzw=",
    "ephemeralPublicKey": "MFkwEwYHKoZIzj0CAQYI…OyHpyVnRod+CpBTMxQ==",
    "transactionId": "a9bf8e71ca58173d42af5f24b57ce047528fb285759b296c12f3d8f2e5926644"
  },
  "version": "EC_v1"
}
```

<Warning>
Send the `paymentData` object serialized as a JSON string. Do not include the `token` wrapper, `paymentMethod` or `transactionIdentifier`, and do not Base64-encode the value — sending an altered structure will cause the payment to be rejected.
</Warning>

**For Google Pay:**

```bash
curl -X POST {direct_link} \
  -H "Content-Type: application/json" \
  -d '{"google_token": "{payment_method_data}"}'
```

The `google_token` parameter must contain the **`paymentMethodData` object** returned by the Google Pay API (`PaymentData.paymentMethodData`), serialized as a JSON string. Send the object exactly as Google returns it — do not extract the inner `token` and do not Base64-encode it.

```json
{
  "type": "CARD",
  "description": "Mastercard •••• 9148",
  "info": {
    "cardNetwork": "MASTERCARD",
    "cardDetails": "9148"
  },
  "tokenizationData": {
    "type": "PAYMENT_GATEWAY",
    "token": "{\"signature\":\"...\",\"intermediateSigningKey\":{...},\"protocolVersion\":\"ECv2\",\"signedMessage\":\"...\"}"
  }
}
```

<Note>
When configuring the Google Pay API on your side, the `tokenizationSpecification` must be of type `PAYMENT_GATEWAY` with `gateway` set to `redsys` and your corresponding `gatewayMerchantId`, so that the resulting `token` is encrypted for processing.
</Note>

<Warning>
Send the **entire** `paymentMethodData` object — including `type`, `info` and the nested `tokenizationData.token` — as a JSON string. Sending only the inner `token`, an altered structure, or a Base64-encoded value will cause the payment to be rejected.
</Warning>

### Browser Data for 3DS (Optional)

When the issuer applies 3D Secure, it evaluates the risk of the payment with data from the customer's browser. The Truust-hosted checkout sends this data automatically. With a custom button, Truust has no access to the customer's browser and sends default values instead.

Sending the real browser data is optional, but it gives the issuer better information and can improve the approval rate when 3DS applies. Add a `browserData` object and the customer's IP (`browserIP`) to the same `POST` you send to the `direct_link`:

```bash
curl -X POST {direct_link} \
  -H "Content-Type: application/json" \
  -d '{
    "google_token": "{payment_method_data}",
    "browserData": {
      "browserUserAgent": "Mozilla/5.0 (iPhone; CPU iPhone OS 18_0 like Mac OS X) ...",
      "browserAcceptHeader": "text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8",
      "browserLanguage": "es-ES",
      "browserColorDepth": "24",
      "browserScreenHeight": "844",
      "browserScreenWidth": "390",
      "browserTZ": "-60",
      "browserJavaEnabled": "false",
      "browserJavascriptEnabled": "true"
    },
    "browserIP": "203.0.113.25"
  }'
```

Every field is optional and sent as a string. Any field you leave out is replaced with a default value.

| Field | How to obtain it in the customer's browser |
|---|---|
| `browserUserAgent` | `navigator.userAgent` |
| `browserAcceptHeader` | The `Accept` header of the customer's browser request to your server |
| `browserLanguage` | `navigator.language` (e.g. `es-ES`) |
| `browserColorDepth` | `screen.colorDepth`. Only `1`, `4`, `8`, `15`, `16`, `24`, `32` and `48` are valid; send `24` for any other value (e.g. `30`) |
| `browserScreenHeight` / `browserScreenWidth` | `screen.height` / `screen.width` |
| `browserTZ` | `new Date().getTimezoneOffset()` (e.g. `-60` in Spain in winter, `-120` in summer) |
| `browserJavaEnabled` | `"false"` |
| `browserJavascriptEnabled` | `"true"` |
| `browserIP` | The customer's public IP, as seen by your server |

Alternatively, you can send the same fields when creating the order in **Step 1**, inside `metadata[emv3ds]`. Values in `metadata[emv3ds]` take precedence over `browserData` and the defaults:

```bash
  -d "metadata[emv3ds][browserUserAgent]=Mozilla/5.0 (iPhone; ...)" \
  -d "metadata[emv3ds][browserLanguage]=es-ES" \
  -d "metadata[emv3ds][browserIP]=203.0.113.25"
```

<Note>
`metadata[emv3ds]` also accepts other EMV 3DS fields. For example, `metadata[emv3ds][threeDSRequestorChallengeInd]=04` asks the issuer to always present the 3DS challenge.
</Note>

### Handling the 3DS Authentication Challenge

When you send the `apple_token` / `google_token` to the `direct_link`, the response is the **payin resource**. There are two possible outcomes:

- **Frictionless** — the payin comes back already resolved (`status: "CONFIRMED"` or `status: "DENIED"`). You can finish the flow as usual.
- **Challenge required** — if the issuer requires 3D Secure authentication, the payin comes back with `status: "CREATED"` and a `provider.challenge_3ds` object containing the data you need to render the authentication form. The payment is **not** finished yet: you must present the challenge to the customer.

Example response when a challenge is required:

```json
{
  "data": {
    "id": 24286726,
    "type": "REDSYS_GOOGLE_PAY",
    "status": "CREATED",
    "provider": {
      "Ds_Order": "324147861",
      "Ds_EMV3DS": {
        "threeDSInfo": "ChallengeRequest",
        "protocolVersion": "2.2.0",
        "acsURL": "https://acs-challenge.example.com/v1/BrowserCReq",
        "creq": "eyJ0aHJlZURTU2VydmVyVHJhbnNJRCI6Ijc4..."
      },
      "challenge_3ds": {
        "acsURL": "https://acs-challenge.example.com/v1/BrowserCReq",
        "creq": "eyJ0aHJlZURTU2VydmVyVHJhbnNJRCI6Ijc4...",
        "method": "post"
      }
    }
  }
}
```

To continue, build an HTML form that **POSTs the `creq` value (as a field named `creq`) to the `acsURL`** and auto-submit it — typically inside an iframe or by redirecting the browser. This renders the issuer's 3DS challenge to the customer:

```html
<form id="challenge-form" method="post" action="{{ provider.challenge_3ds.acsURL }}">
  <input type="hidden" name="creq" value="{{ provider.challenge_3ds.creq }}" />
</form>
<script>document.getElementById('challenge-form').submit();</script>
```

<Note>
Detect this case by checking `status === "CREATED"` together with the presence of `provider.challenge_3ds`. A `CONFIRMED` or `DENIED` status means the payment was resolved without a challenge.
</Note>

After the customer completes the challenge, the ACS notifies Truust and the payment is finalized automatically — the final result is delivered through the same webhook events described in **Step 4**.

From this point, the payment confirmation and webhook flow is the same as described in **Step 4** and **Step 5**.
