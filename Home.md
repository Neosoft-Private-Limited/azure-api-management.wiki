## Description

Azure API Management is a hybrid, multicloud management platform for APIs across all environments. API Management (APIM) is Azure's API gateway service allowing you to create consistent, modern APIs for a variety of backend services. APIM provides powerful capabilities, such as _rate-limiting, quotas, and security_. These capabilities can be applied to existing backend services without requiring any additional code.

Azure API Management is considered as a secure, scalable, and reliable way of **publishing, consuming, and managing the execution of APIs over the Azure platform**. 

![AzureAPI](https://user-images.githubusercontent.com/80381121/201345769-04220055-9989-43dc-8aee-c6be04c976c8.JPG)

## Azure API Management Components

**1. API Gateway**

API Gateway resides in a top layer of our backend services, it is a frontend that works like a proxy. All requests come to the gateway, route them to appropriate services, and return the results. Authentication, authorization, and restrictions are done in this layer. When a request is received that proper with the validations and limitations, it is forwarded to the backend. It enables us to easily access needs such as Cache, Logging, Request and response transformation, and analytical data.

**2. Azure Portal**

It is an interface that allows developers to configure and manage their APIs. It allows us to separate the management of users, analytical data, policy definitions, APIs in different projects as products.

**3. Developer Portal**

The developer portal provides a portal with an auto-generated API catalog, documentation, and code samples. A developer portal is a place where API consumers come to find and learn about API details. The developer can find the API key to subscribe to APIs and provide a console for testing API endpoints.

## Azure API Management Benefits

* Central interface to consolidate and manage thousands of APIs across multiple platforms.
* Secures backend services access to APIs with API keys
* Caches backend responses if set up.
* Easy authentication and access control for API security and access.
* Define end-to-end policies for inbound and outbound traffic.
* Documentation and publishing
* Reporting and reviewing usage analytics.
* Tracking APIs for errors in real-time
