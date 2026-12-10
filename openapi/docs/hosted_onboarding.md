In order to process payments, each of your customers (whom we refer to as `businesses`) will have to be onboarded on our platform. Once they are added they go through an approval process. JustiFi's hosted onboarding provides you with an easy-to-implement, user-friendly way to collect the required business and financial information from each business within your platform. Once approved, your business can process payments through JustiFi.

To onboard a new business via hosted onboarding:
1. Get an access token
2. Create a business
3. Generate a web component token
4. Include JustiFi Hosted Onboarding in your application
5. (optional) Listen for onboarding messages
6. Check the underwriting status of the sub account connected to the business

### 1. Get an access token
On your backend, using your client id and client secret from the **"Developer"** > **"API Keys"** section in the user menu of the JustiFi Portal ([https://portal.justifi.tech/developer/credentials](https://portal.justifi.tech/developer/credentials)), generate an [access token](https://docs.justifi.tech/api-spec#tag/API-Credentials/operation/CreateAccessToken).

```
function getToken() {
  return fetch('https://api.justifi.ai/oauth/token', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      "client_id": "YOUR CLIENT ID",
      "client_secret": "YOUR CLIENT SECRET"
    })
  })
  .then(response => response.json())
  .then(data => data.access_token);
}

const token = await getToken();
```

### 2. Create a business
From your backend create a business using the [Business API](https://docs.justifi.tech/api-spec#tag/Business/operation/CreateBusiness). A business only requires one parameter (e.g. `legal_name`) but you can pass as much information about your customer as you have. When you render the web component all the data you passed to the business will be pre-filled in the form and can be updated by your customer. 
```
async function createBusiness(token) {
  const response = await fetch('https://api.justifi.ai/v1/entities/business', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`
    },
    body: JSON.stringify({
      "legal_name": "First Business"
    })
  });
  const data = await response.json();
  return data;
}

const business = await createBusiness(token);
```

### 3. Generate a web component token
To render the Hosted Onboarding form, you must generate a web component token. This is a short-lived token intended to grant temporary, fine-grained access. The web component requires the role `write:business:${businessId}`, with the ID of the business created in the previous step.

_Note:The web component token expires after 60 minutes. If the onboarding flow takes longer than that to complete, you’ll need to generate a new web component token and reinitialize the component with the refreshed token._

```
async function getWebComponentToken(token, businessId) {
  const response = await fetch('https://api.justifi.ai/v1/web_component_tokens', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${token}`
    },
    body: JSON.stringify({
      "resources": [`write:business:${businessId}`]
    })
  });
  const data = await response.json();
  return data.access_token;
}

const webComponentToken = await getWebComponentToken(token, business.id);
```

### 4. Include JustiFi Hosted Onboarding in your application
To present the JustiFi hosted onboarding form to your user, create an iframe with the following source:\
`https://components.justifi.ai/onboarding?business_id=BUSINESS_ID&web_component_token=WEB_COMPONENT_TOKEN`,\
where `BUSINESS_ID` is the `business_id` that was created in step 2 and `WEB_COMPONENT_TOKEN` is the `access_token` that was created in step 3.\
This iframe will present your user with a multi-step form where they can enter the business and financial information needed for approval. Upon submission, a success message will display.

Optionally, add a `completed_redirect_url` parameter to send your user to a page of your own once the form is submitted:\
`https://components.justifi.ai/onboarding?business_id=BUSINESS_ID&web_component_token=WEB_COMPONENT_TOKEN&completed_redirect_url=ENCODED_URL`,\
where `ENCODED_URL` is a URL-encoded absolute URL on your platform. Without it, the iframe shows JustiFi's own confirmation screen.

<!-- (*Note: Passing a `sub_account_id` to the iframe instead of a `business_id` is still supported but will be deprecated soon*)} -->


### 5. (optional) Listen for onboarding messages

The hosted onboarding iframe posts a message to the parent window when onboarding completes, and whenever the form raises an error. This allows your platform to take a next step, for example closing a modal, redirecting to another page, or showing your own error state.

```js
const JUSTIFI_ORIGIN = 'https://components.justifi.ai';

const handleOnboardingMessage = (e) => {
  // The iframe posts with targetOrigin '*', so check the origin yourself.
  if (e.origin !== JUSTIFI_ORIGIN) return;

  const { eventType, data } = e.data || {};

  if (eventType === 'justifi.onboarding.completed') {
    // data.response is the provisioning API response
    // Handle successful onboarding
  }

  if (eventType === 'justifi.onboarding.error') {
    // data is { message, errorCode, severity }
    // Not every error is a failed submission - see below
  }
};

window.addEventListener('message', handleOnboardingMessage);
```

#### The messages

| `e.data.eventType` | Sent when | `e.data.data` |
|---|---|---|
| `justifi.onboarding.completed` | Your user submitted the form and provisioning succeeded | `{ response }`, the provisioning API response |
| `justifi.onboarding.error` | The form raised an error, not only on a failed submission | `{ message, errorCode, severity }` |

A failed submission does **not** send `justifi.onboarding.completed`. It sends `justifi.onboarding.error`.

#### Handling `justifi.onboarding.error`

This message is sent for every error the form surfaces, including ones that are not a failed submission. Branch on `errorCode` and `severity` rather than treating every error as terminal.

| `errorCode` | `severity` | What happened |
|---|---|---|
| `missing-props` | `error` | The iframe URL is missing `business_id` or `web_component_token` |
| `not-authenticated` | `error` | The web component token is invalid or has expired. Generate a new one (step 3) and reload the iframe |
| `provisioning-already-requested` | `info` | This business has already been submitted for provisioning. This is not a failure, check the sub account status instead (step 6) |
| `invalid-parameter` | `error` | The API rejected a value in the request |
| `fetch-error` | `error` | Any other API failure, including a failed provisioning submission. The iframe displays the message to your user |

#### Redirecting after completion

On success the iframe navigates itself away, to JustiFi's confirmation screen by default, or to the `completed_redirect_url` you passed in step 4. The `justifi.onboarding.completed` message is posted before that navigation, so you can use the message, the redirect, or both.

### 6. Check the underwriting status of the sub account connected to the business

Once your business submits the onboarding form
1. We will provision your business for payment processing and create a `sub account` for this business. This sub account is the representation of your business for payment processing.
2. We'll review the submitted information. This approval process can take up to a few business days. In order to check the account's onboarding status, call the [Get a Sub Account endpoint](https://docs.justifi.tech/api-spec#tag/Sub-Accounts/operation/GetSubAccount) or use an event publisher to subscribe to the [`sub_account.updated` events](https://docs.justifi.tech/api-spec#tag/Events/operation/subAccountEvent)

#### Retrieve a sub account
```sh
curl -X GET https://api.justifi.ai/v1/sub_accounts/ACCOUNT_ID \
    -H 'Authorization: Bearer [access_token]' \
    -H 'Accept: application/json'
```

### Canada Onboarding

When using a Canadian platform, the hosted onboarding form automatically adapts to collect Canada-specific information. The flow follows the same steps described above, but certain fields and requirements change based on the business's country of establishment.

| Area | United States | Canada |
|------|--------------|--------|
| Tax ID / Business Number | Required | Optional |
| SSN / SIN | Required (SSN) | Optional (SIN) |
| Postal code format | 5-digit ZIP | A1A 1A1 |
| State / Province | US states | Canadian provinces |
| Bank identification | Routing number (9 digits) | Transit number (5 digits) + Institution number (3 digits) |
| Financial documents | Voided check or bank statement | Voided check or bank letter |
| Business documents | Not required | Required (articles of incorporation or business registration) |
| Identity documents | Not required | Required — two per owner (one Group 1 + one Group 2) |

#### Document requirements for Canada

Canadian onboarding requires three categories of documents:

**Financial document** — one of the following:
- Voided check
- Bank letter

**Business document** — one of the following:
- Articles of incorporation
- Business registration

**Identity documents** — each business owner must provide two identity documents, one from each group:

*Group 1 (government-issued photo ID) — one per owner:*
- Canadian passport
- Canadian driver's license
- Canadian government-issued ID card
- Permanent resident card
- Certificate of Indian Status
- US state-issued driver's license

*Group 2 (supporting identity document) — one per owner:*
- Nexus Card (photo ID)
- Canadian citizenship/naturalization card or certificate
- Foreign passport
- Canadian birth certificate
- Social Insurance Number (SIN) card
- Social Security Number (SSN) card

For example, if a business has two owners, the onboarding form will require two Group 1 documents and two Group 2 documents (one of each per owner).
