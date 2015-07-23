# Infrastructure

## Option A
**Using AWS Gateway API, AWS Lambda, AWS S3**

![](https://s3.amazonaws.com/data-act-demo/Data_Act_API_Infrastructure_Proposal.png)

All services are developed with nodejs.  
* Data Act API - hapijs, AWS Lib
* Build Service - gulpjs, AWS Lib
* Deployment Service - AWS Lib

### Cons
* Relies heavily on AWS
* API Keys are global and not isolated per API
* Cannot throttle per API Key
* Cannot configure environment variables for lambda functions

### Pros
* Auto SDK generation - Android, IOS, Javascript
* All Managed by AWS - Autoscale and provisioning

### Supports
* API key management
* API key REST API - Used by Data Act API to register new keys
* Logging and Metrics via AWS CloudWatch
* Throttling per API
* Staging environments
* Versioning via API cloning
* Continuous deployment
