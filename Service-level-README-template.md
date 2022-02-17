## About this template
Customers in an AWS Service or SDK guide are directed to a service-level README if they choose the link to GitHub from a single action or scenario code example - for example from [Create an Amazon SNS topic using an AWS SDK](https://docs.aws.amazon.com/sns/latest/dg/example_sns_CreateTopic_section.html).  The README is designed to enable customers to scan the contents and grasp the context, and understand how to find and run examples.

### Template structure
* Title - [short service name] code examples for [short SDK name]
* Overview
    1. A high-level description of the purpose of the folder.
    2. A brief description of the service.
* Important
* Code examples
  * Single action
  * Scenario
  * Cross-service
* Running the examples
* Tests
* Additional resources


It should contain the following sections:

*Overview*

    1. A high-level description of the purpose of the folder.
    2. A brief description of the service.

*Important* (with icon: Windows button + colon to add ‘warning’ emoji to title)

    1. Charges note. (see suggested text below)
    2. Least privilege note. (see suggested text below)
    3. Region limitations note. (see suggested text below)

*Code example*

    * List of code examples for the service. Each entry has a linked real-world description of the what the example does, and the primary API function call. Use the gerund form of the verb.
    * May contain the following sections:
        * Cross-service examples
        * API examples
        * Usage scenarios

*Running the examples*

    * Minimum instructions required to run examples. This will vary from language to language, but should include a Prerequisites section. If there are language level prerequisites (i.e. that apply to all examples) put them in the language level README, and link to it as one of the prerequisites for the service level.
    * This golden rule is to ensure users have the information they require to run the examples.

*Tests*

    * Instructions for running unit tests (if you have a single description for this at the language level README, link to it).
    * Note about cost of Unit tests (if mocking is not used)

*Additional resources* 

    * Links to relevant guides and repos



Example:

# Amazon S3 code examples for JavaScript SDK v3

## Overview

The code examples in this directory demonstrate how to work with Amazon Simple Storage Service (Amazon S3) using AWS SDK for JavaScript v3.

Amazon S3 is an object storage service that offers industry-leading scalability, data availability, security, and performance.


## ⚠️ Important

* Running this code might result in charges to your AWS account. 
* Running the unit tests might result in charges to your AWS account. [optional]
*  We recommend that you grant your code least privilege. At most, grant only the minimum permissions required to perform the task. For more information, see Grant least privilege (https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#grant-least-privilege) in the AWS Identity and Access Management User Guide. 
* This code has not been tested in every AWS Regions. Some AWS services are available only in specific Regions (https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services).

## Code examples

### Single action examples

* Creating and uploading objects to an Amazon S3 bucket (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/s3/src/s3_create_and_upload_objects.js)  (PutObjectCommand)
* Creating a Amazon S3 bucket (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/s3/src/s3_createbucket.js) (CreateBucketCommand)
* Deleting all objects from an Amazon S3 bucket (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/s3/src/s3_delete_all_objects.js) (DeleteBucketCommand)
* Deleting an object from an Amazon S3 bucket (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/s3/src/s3_delete_object.js) (DeleteObjectCommand)
* Deleting multiple objects from an Amazon S3 bucket (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/s3/src/s3_delete_multiple_objects.js) (DeleteObjectsCommand)
* Deleting an Amazon S3 bucket policy (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/s3/src/s3_deletebucketpolicy.js) (DeleteBucketCommand)
* Deleting an Amazon S3 bucket website policy (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/s3/src/s3_deletebucketwebsite.js) (DeleteBucketWebsiteCommand)

### Scenario examples

* S3 basics (http://s3_basics/)

## Cross-service examples

* Hosting a website on an S3 bucket (http://hosting%20a%20website%20on%20an%20s3%20bucket/)

## Running the code examples

Lorem ipsum dolor sit amet consectetur adipisicing elit. Maxime mollitia, molestiae quas vel sint commodi repudiandae consequuntur voluptatum laborum numquam blanditiis harum quisquam eius sed odit fugiat iusto fuga praesentium.

## Prerequisites

* Create an IAM user in your AWS account. For more information, see Creating an IAM user in your AWS account (https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console).
* Give the IAM user the minimum required permissions for the code example, such as AmazonSNSFullAccess (https://console.aws.amazon.com/iam/home#/policies/arn:aws:iam::aws:policy/AmazonSNSFullAccess). For more information, see Adding permissions to a user (https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_change-permissions.html#users_change_permissions-add-console).
* Maxime mollitia, molestiae quas vel sint commodi
* Consequuntur voluptatum laborum numquam 

## Tests

For more information, see the README (https://github.com/awsdocs/aws-doc-sdk-examples/blob/master/javascriptv3/example_code/README.rst).
*Note*: Running unit tests might incur a cost.


## Additional resources

* AWS SDK for JavaScript v3 repo (https://github.com/aws/aws-sdk-js-v3)
* AWS SDK for JavaScript v3 Developer Guide (https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/s3-examples.html)
* AWS SDK for JavaScript v3 API Reference Guide (https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/clients/client-s3/index.html)


Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved. SPDX-License-Identifier: Apache-2.0




Appendices

1. Tabbed SDK example links in Service Guide

[Image: image.png]
2. Top-level SDK information topic in Service Guides

