## General Program Flow and Readability
### Standards
* Code examples should prioritize educational value and readability:
* Examples should not include code that only duplicates an API reference without additional information or context.
* Function and variable names must be clear and free of typos, with consistent capitalization and naming patterns.
* Complex logic should include descriptive comments.
* Examples must not include unreacheable code, code that does not compile or run, or code that is commented out.
* Prefer to create files as part of the examples to limit including multiple "[example].txt" files throughout the repository.
* When constructing SQL queries, use parameterized values instead of directly concatenating commands with user input.
* Console setup should not be required in order for the example to run. Any setup should happen as part of a CFN or CDK template or script, or in the program itself. The only exception is for "feature access", such as enabling access to a Bedrock model.
* Provide customers with appropriate context in published documentation through metadata and snippet organization.

### Specification Instructions
* Describe the program flow and instructions for readability, file creation, and CFN or CDK resource deployment. 


## Code Comments
### Standards
* Code comments must be descriptive, use complete sentences (with punctuation), and be free of typos or grammatical errors. 
* Language owners may establish their own patterns for comments (such as parameter and method descriptions) and should follow those patterns consistently.

### Specification Instructions
* Describe any important comments that should be included in all implementations.

### Examples
* [Python S3 CreateBucket](https://docs.aws.amazon.com/code-library/latest/ug/s3_example_s3_CreateBucket_section.html)


## Pagination
### Standards
* When pagination is available (determined by checking the service client for paginators), the available paginator must be used. 
* In cases where a subset of items is intentionally fetched, it should be noted in the code comments.
* If the intent is listing "all" items, pagination should be included to return all pages of data.
* Hello Service examples should still demonstrate pagination if available, but can log the total count of items (along with a subset of the list, if desired) instead of listing all items.

### Specification Instructions
* Indicate where pagination is required.

### Examples
* [.NET EC2 DescribeInstanceTypes](https://docs.aws.amazon.com/code-library/latest/ug/ec2_example_ec2_DescribeInstanceTypes_section.html)


## Waiters
### Standards
* When a waiter is available, it should be used in the example. 
* If no waiter is available, the program should poll for the applicable status before continuing. 
* If a sleep() function is used, a descriptive comment must be included explaining why.

### Specification Instructions

### Examples


## Error Handling
### Standards

### Specification Instructions

### Examples


## Resource Strings
### Standards

### Specification Instructions

### Examples


## Security (Username/Passwords)
### Standards

### Specification Instructions

### Examples

## Test Coverage
### Standards

### Specification Instructions

### Examples


## Configuration Explanations
### Standards

### Specification Instructions

### Examples



## Resource Creation and Cleanup
### Standards

### Specification Instructions

### Examples



## Digital Assets and Sample Files
### Standards

### Specification Instructions

### Examples



## Hello Service
### Standards

### Specification Instructions

### Examples


