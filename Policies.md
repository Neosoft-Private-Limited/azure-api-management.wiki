## Description

In Azure API Management, API publishers can change API behavior through configuration using **policies**. Policies are a collection of statements that are run sequentially on the request or response of an API.

The policy XML configuration is divided into _inbound_, _backend_, _outbound_, and _on-error_ sections.  

* **Inbound Policies** – These policies are executed when the API management API is called.
* **Backend Policies** – These policies are executed when API management calls the Backend APIs
* **Outbound Policies** – These policies are executed when API management returns the response to the caller.
* **On-Error Policies** – If there are any errors during execution, all the policies would be skipped, and on error policies would be executed.

### Demo Video

Demo video to get the clear view of above module.

[![AzureAPIM3](https://user-images.githubusercontent.com/80381121/201322481-f99ed2b1-7c3a-4296-8355-494a4a7bbd0a.png)](https://user-images.githubusercontent.com/80381121/201318970-c0193343-598d-440f-9de1-e2e7756b58e2.mp4)

Demo video for adding **Inbound Policies**.

[![AzureAPIM3](https://user-images.githubusercontent.com/80381121/201322481-f99ed2b1-7c3a-4296-8355-494a4a7bbd0a.png)](https://user-images.githubusercontent.com/80381121/201318871-3251f7ac-66cf-423d-8b5a-705afef4e2d6.mp4)

Demo video for adding **Outbound Policies**.

[![AzureAPIM3](https://user-images.githubusercontent.com/80381121/201322481-f99ed2b1-7c3a-4296-8355-494a4a7bbd0a.png)](https://user-images.githubusercontent.com/42858836/201335757-60a82d46-78cb-41df-81a8-c3fad66869f0.mp4)