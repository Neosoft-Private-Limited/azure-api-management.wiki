### Introduction
- In Azure API Management, subscriptions are the most common way for API consumers to access APIs published through an API Management instance.
- By publishing APIs through API Management, you can easily secure API access using subscription keys. Developers who need to consume the published APIs must include a valid subscription key in HTTP requests when calling those APIs. Without a valid subscription key, the calls are rejected immediately by the API Management gateway.

### Scope of subscription Key:
1. All APIs: Grant access to all the APIs within an API Management instance.
2. API: Grant access to the single API.
3. Product: subscription Key associated with a single **Product** scope.

_**Note: Developer portal only have the product scope subscriptions and you can see the subscriptions under the User Profile section.**_