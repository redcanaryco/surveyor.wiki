## Microsoft Defender for Endpoint

In order to use Microsoft Defender for Endpoint with Surveyor the following information is needed from Defender: 
- tenantId
- appId
- appSecret (this should be your application key)

Instructions for how to create and retreive those can be found at https://docs.microsoft.com/en-us/microsoft-365/security/defender-endpoint/exposed-apis-create-app-webapp?view=o365-worldwide

The permissions the API needs for Surveyor to work is  ```AdvancedQuery.Read.All```. 
