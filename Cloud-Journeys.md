## What is a Cloud Journey?

When you're learning the AWS SDK for a new AWS service, sometimes small code examples aren't enough. You need to see everything in context. Cloud Journeys exist to fill this gap. A Cloud Journey consists of a working application that you can deploy to your AWS account, technical manuals explaining how to perform the deployment, and a case study explaining the decision making process that led to the final product.

If you've ever wondered when, where, or how you would use an AWS service, a Cloud Journey may be able to help.

## Cloud Journey application structure

The primary goal of every Cloud Journey is to teach you how to use the AWS SDK. However, deploying every AWS resource needed for an application using only the SDK is not recommended. We leverage the AWS Cloud Development Kit (CDK) to create a maintainable deployment model. The CDK is typically used to deploy service resources that do not have language-specific logic. For example, Amazon API Gateway, Amazon Cognito, Amazon CloudFront, and Amazon S3 will often be deployed using the CDK.

Services that are germane to the Cloud Journey's feature set will be called using the SDK. This SDK usage will be duplicated across the supported SDK languages.

### Example structure
- CDK
  - API Gateway
  - Amazon Cognito
  - Amazon S3
- Upload Lambda
  - .NET function
  - C++ function
  - Java function
  - JavaScript function
  - Kotlin function
  - PHP function
  - Python function
  - Ruby function
  - Rust function

## Current Cloud Journeys

## Contributing to Cloud Journeys
