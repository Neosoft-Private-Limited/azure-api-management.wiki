### Introduction
- In Azure API Management, subscriptions are the most common way for API consumers to access APIs published through an API Management instance.
- By publishing APIs through API Management, you can easily secure API access using subscription keys. Developers who need to consume the published APIs must include a valid subscription key in HTTP requests when calling those APIs. Without a valid subscription key, the calls are rejected immediately by the API Management gateway.

### Scope of subscription Key:
1. All APIs: Grant access to all the APIs within an API Management instance.
2. API: Grant access to the single API.
3. Product: subscription Key associated with a single **Product** scope.

_**Note: Developer portal only have the product scope subscriptions and you can see the subscriptions under the User Profile section.**_

### Demo Video
*Part 1: with Azure portal-> Api Management Service*
[![Part1](https://user-images.githubusercontent.com/80381121/201322481-f99ed2b1-7c3a-4296-8355-494a4a7bbd0a.png)](https://user-images.githubusercontent.com/88362571/201462395-136ce018-76a2-471d-a054-b66d69a477bf.mp4)

*Part 2 : with Developer portal*
[![Part2](https://user-images.githubusercontent.com/80381121/201322481-f99ed2b1-7c3a-4296-8355-494a4a7bbd0a.png)](https://user-images.githubusercontent.com/88362571/201462420-0d53dd96-502d-4810-8f58-0802260c3e4a.mp4)

