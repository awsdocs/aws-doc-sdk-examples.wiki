# Java Code Examples Standards 

This document summarizes important points for writing and reviewing code examples written for the AWS SDK for Java V2. For more information on tools and standards, see the complete list in [TCX Code Examples Standards](https://quip-amazon.com/KEBiAxE5aLO9).


## General Structure

Service folders with examples should follow the common structure that uses folders for Actions, Scenarios, and Tests, with a top level POM file.

### Hello Examples
Java Hello Service examples can use Sync clients and where available, use Paginator method calls. Typically, a Hello program should show usage of a single operation.

```
 public static void listRecentFindings(Inspector2Client inspectorClient) {
        final int MAX_FINDINGS = 10;
        int totalLogged = 0;

        try {
            // Build initial request with page size
            ListFindingsRequest request = ListFindingsRequest.builder()
                    .maxResults(MAX_FINDINGS)
                    .build();

            // Paginator returns an iterable over responses
            ListFindingsIterable responses = inspectorClient.listFindingsPaginator(request);

            for (ListFindingsResponse response : responses) {
                List<Finding> findings = response.findings();
                if (findings == null || findings.isEmpty()) {
                    continue;
                }

                for (Finding finding : findings) {
                    if (totalLogged >= MAX_FINDINGS) {
                        break;
                    }

                    logger.info("   Title: {}", finding.title());
                    logger.info("   Severity: {}", finding.severity());
                    logger.info("   Status: {}", finding.status());
                    logger.info("   Last Observed: {}", finding.lastObservedAt());
                    logger.info("");

                    totalLogged++;
                }

                if (totalLogged >= MAX_FINDINGS) {
                    break;
                }
            }

            if (totalLogged == 0) {
                logger.info(" No findings found.");
            } else {
                logger.info(" Displayed {} recent finding(s).", totalLogged);
            }

        } catch (Inspector2Exception e) {
            logger.info(" Error listing findings: {}", e.awsErrorDetails().errorMessage());
        }
    }

```

### Scenario Examples

Scenario code examples should use the Java Async client. These examples demonstrate how to perform asynchronous service calls, where each method returns a CompletableFuture. The calling code can then retrieve the result using .join() or handle errors via exception handling, allowing for non-blocking, scalable interactions with AWS services.

A well-structured scenario should follow this pattern:

Main entry point (main)

Calls the scenario runner method and handles any high-level exceptions.

Scenario runner (runScenario)

Encapsulates the step-by-step execution of the scenario.

Calls the individual service operations in sequence.

Wraps all steps in a try/catch/finally to ensure proper cleanup in case of errors.

Service operations are located in a separate class (ie, InspectorActions)

All AWS service operations are implemented in a separate helper class. This class manages the service client using a singleton pattern, typically exposed through a method named getAsyncClient().

```
private static Inspector2AsyncClient getAsyncClient() {
        if (inspectorAsyncClient == null) {
            SdkAsyncHttpClient httpClient = NettyNioAsyncHttpClient.builder()
                    .maxConcurrency(100)
                    .connectionTimeout(Duration.ofSeconds(60))
                    .readTimeout(Duration.ofSeconds(60))
                    .writeTimeout(Duration.ofSeconds(60))
                    .build();

            ClientOverrideConfiguration overrideConfig = ClientOverrideConfiguration.builder()
                    .apiCallTimeout(Duration.ofMinutes(2))
                    .apiCallAttemptTimeout(Duration.ofSeconds(90))
                    .retryStrategy(RetryMode.STANDARD)
                    .build();

            inspectorAsyncClient = Inspector2AsyncClient.builder()
                    .httpClient(httpClient)
                    .overrideConfiguration(overrideConfig)
                    .build();
        }
        return inspectorAsyncClient;
    }
```

Each method is asynchronous, returning a CompletableFuture.

The scenario runner calls these methods via .join() to retrieve results synchronously for step-by-step demonstrations.

Example structure:

```
Main.java
 └─ main() → runScenario(inspectorActions)
     └─ runScenario() calls multiple async service operations
         └─ InspectorActions.java (or ServiceActions.java)
             ├─ getAccountStatusAsync()
             ├─ enableInspectorAsync()
             ├─ listFindingsAsync()
             └─ other service calls…

```

Benefits of this pattern:

Separation of concerns: scenario logic is distinct from service logic.

Robust error handling: cleanup and exception propagation can be centralized in runScenario.

Async-friendly: uses the async client consistently while allowing step-by-step flow in demos.

### Example of a service call that uses `CompletableFuture#whenComplete`

Use the `CompletableFuture#whenComplete()` method as the final completion stage to handle both successful responses and exceptions in a structured way. This approach ensures that results are properly consumed while exceptions are not silently ignored. For instance, if a `ResourceNotFoundException` occurs, the code should rethrow it as a `CompletionException` with a clear and actionable message. By doing so, errors remain visible to the caller, enabling better debugging and error propagation. This pattern prevents swallowed exceptions, maintains predictable execution flow, and ensures that meaningful error messages are preserved.

```
   /**
     * Creates a new map with the specified name and configuration.
     *
     * @param mapName the name of the map to be created
     * @return a {@link CompletableFuture} that, when completed, will contain the Amazon Resource Name (ARN) of the created map
     * @throws CompletionException if an error occurs while creating the map, such as exceeding the service quota
     */
     public CompletableFuture<String> createMap(String mapName) {
        MapConfiguration configuration = MapConfiguration.builder()
            .style("VectorEsriNavigation")
            .build();

        CreateMapRequest mapRequest = CreateMapRequest.builder()
            .mapName(mapName)
            .configuration(configuration)
            .description("A map created using the Java V2 API")
            .build();

        return getClient().createMap(mapRequest)
            .whenComplete((response, exception) -> {
                if (exception != null) {
                    Throwable cause = exception.getCause();
                    if (cause instanceof ServiceQuotaExceededException) {
                        throw new CompletionException("The operation was denied because the request would exceed the maximum quota.", cause);
                    }
                    throw new CompletionException("Failed to create map: " + exception.getMessage(), exception);
                }
            })
            .thenApply(response -> response.mapArn()); // Return the map ARN
    }
```

### Exception Handling in Scenarios

When implementing scenario methods, follow these best practices for exception handling and resource cleanup:

Wrap the entire runScenario method in a try/catch/finally block.

The try block contains all normal scenario steps (API calls, logging, user prompts).

The catch block logs any exceptions that occur during execution.

Exceptions are rethrown after logging to propagate them up the call stack, allowing higher-level handlers to react appropriately.

Track resources that require cleanup

Any resource created during the scenario (e.g., filters, enabled Inspector state) should be tracked using local variables (filterArn, inspectorEnabled).

These variables are used in the finally block to ensure cleanup occurs, even if an exception is thrown before the scenario completes.

### Perform cleanup in the finally block

Delete temporary resources (ie, filters) and reset service state (disable Inspector) to avoid leaving AWS artifacts in the user account.

Each cleanup operation should have its own try/catch to prevent cleanup failures from masking the original exception.

### Propagation of exceptions

Any exception thrown during scenario execution should not be swallowed.

After performing cleanup in the finally block, the exception should either be rethrown ensuring calling methods are aware of the failure. Example pattern for runScenario().

```
public static void runScenario(InspectorActions actions) {
    String filterArn = null;
    boolean inspectorEnabled = false;

    try {
        // Step 1–9: scenario operations
        // e.g., enable Inspector, create filters, list findings, etc.
    } catch (Exception ex) {
        logger.error("Scenario encountered an error: {}", ex.getMessage(), ex);
        throw ex; // propagate the exception
    } finally {
        // Cleanup temporary resources
        if (filterArn != null) {
            try {
                actions.deleteFilterAsync(filterArn).join();
                logger.info("Cleanup: Filter deleted.");
            } catch (Exception e) {
                logger.warn("Failed to delete filter during cleanup: {}", e.getMessage(), e);
            }
        }
        if (inspectorEnabled) {
            try {
                actions.disableInspectorAsync(null).join();
                logger.info("Cleanup: Inspector disabled.");
            } catch (Exception e) {
                logger.warn("Failed to disable Inspector during cleanup: {}", e.getMessage(), e);
            }
        }
    }
}
```

### Waiters
When the AWS SDK for Java SDK support Waiters, use them. 

```
public CompletableFuture<String> createSecurityGroupAsync(String groupName, String groupDesc, String vpcId, String myIpAddress) {
        CreateSecurityGroupRequest createRequest = CreateSecurityGroupRequest.builder()
            .groupName(groupName)
            .description(groupDesc)
            .vpcId(vpcId)
            .build();

        return getAsyncClient().createSecurityGroup(createRequest)
            .thenCompose(createResponse -> {
                String groupId = createResponse.groupId();

                // Waiter to wait until the security group exists
                Ec2AsyncWaiter waiter = getAsyncClient().waiter();
                DescribeSecurityGroupsRequest describeRequest = DescribeSecurityGroupsRequest.builder()
                    .groupIds(groupId)
                    .build();

                CompletableFuture<WaiterResponse<DescribeSecurityGroupsResponse>> waiterFuture =
                    waiter.waitUntilSecurityGroupExists(describeRequest);

                return waiterFuture.thenCompose(waiterResponse -> {
                    IpRange ipRange = IpRange.builder()
                        .cidrIp(myIpAddress + "/32")
                        .build();

                    IpPermission ipPerm = IpPermission.builder()
                        .ipProtocol("tcp")
                        .toPort(80)
                        .fromPort(80)
                        .ipRanges(ipRange)
                        .build();

                    IpPermission ipPerm2 = IpPermission.builder()
                        .ipProtocol("tcp")
                        .toPort(22)
                        .fromPort(22)
                        .ipRanges(ipRange)
                        .build();

                    AuthorizeSecurityGroupIngressRequest authRequest = AuthorizeSecurityGroupIngressRequest.builder()
                        .groupName(groupName)
                        .ipPermissions(ipPerm, ipPerm2)
                        .build();

                    return getAsyncClient().authorizeSecurityGroupIngress(authRequest)
                        .thenApply(authResponse -> groupId);
                });
            })
            .whenComplete((result, exception) -> {
                if (exception != null) {
                    if (exception instanceof CompletionException && exception.getCause() instanceof Ec2Exception) {
                        throw (Ec2Exception) exception.getCause();
                    } else {
                        throw new RuntimeException("Failed to create security group: " + exception.getMessage(), exception);
                    }
                }
            });
    }

```

### Paginators 
Example usage of paginators as per the general standards. 
```
public CompletableFuture<Void> listAllObjectsAsync(String bucketName) {
        ListObjectsV2Request initialRequest = ListObjectsV2Request.builder()
            .bucket(bucketName)
            .maxKeys(1)
            .build();

        ListObjectsV2Publisher paginator = getAsyncClient().listObjectsV2Paginator(initialRequest);
        return paginator.subscribe(response -> {
            response.contents().forEach(s3Object -> {
                logger.info("Object key: " + s3Object.key());
            });
        }).thenRun(() -> {
            logger.info("Successfully listed all objects in the bucket: " + bucketName);
        }).exceptionally(ex -> {
            throw new RuntimeException("Failed to list objects", ex);
        });
    }
```

### Text blocks 
Examples should use JDK 17+ and use a Java Text blocks for large amount of text. . 

```
logger.info("""
            The Amazon Elastic Container Registry (ECR) is a fully-managed Docker container registry 
            service provided by AWS. It allows developers and organizations to securely 
            store, manage, and deploy Docker container images. 
            ECR provides a simple and scalable way to manage container images throughout their lifecycle, 
            from building and testing to production deployment.\s
                        
            The `EcrAsyncClient` interface in the AWS SDK provides a set of methods to 
            programmatically interact with the Amazon ECR service. This allows developers to 
            automate the storage, retrieval, and management of container images as part of their application 
            deployment pipelines. With ECR, teams can focus on building and deploying their 
            applications without having to worry about the underlying infrastructure required to 
            host and manage a container registry.
            
           This scenario walks you through how to perform key operations for this service.  
           Let's get started...
          """);
```
### Comments
Java methods should provide [JavaDoc](https://www.oracle.com/technical-resources/articles/java/javadoc-tool.html) details that provides a summary, parameters, exceptions, and return type below the snippet tag. 

```
// snippet-start:[ecr.java2.create.repo.main]
/**
 * Creates an Amazon Elastic Container Registry (Amazon ECR) repository.
 *
 * @param repoName the name of the repository to create
 * @return the Amazon Resource Name (ARN) of the created repository, or an empty string if the operation failed
 * @throws IllegalArgumentException if the repository name is null or empty
 * @throws RuntimeException         if an error occurs while creating the repository
 */
public String createECRRepository(String repoName) {
```


### Scenarios classes 
When a service is added or updated, update the Java V2 Github repo so it will be included in the build/lint/format and Weathertop application.

New scenarios should have two classes. One class that uses main() controls the flow of the program. The other class, which is the Action class contains SDK method calls that uses the Async Java client.
 
You can create Request objects separately for service method calls. You can also use lambda expressions if you feel that makes sense for the example.

### AWS database query operations
Use parameterized values for any AWS database query operations. (See the Redshift scenario as an example).

### Import statements
Import statements should not include any unused imports, wildcards, and be ordered alphabetically.

### Java Integration Tests

#### Annotations

Use @Test to mark test methods.

Tag integration tests with @Tag("IntegrationTest").

Use @Order(n) to control test execution order (e.g., @Order(1) for the first test).

Exception Handling

Wrap the test code inside assertDoesNotThrow() to ensure that the code executes without throwing exceptions:

```
 @Test
    @Tag("IntegrationTest")
    @Order(1)
    public void testHelloService() {
        assertDoesNotThrow(() -> {
            HelloInspector.checkAccountStatus(inspector);
            HelloInspector.listRecentFindings(inspector);
            HelloInspector.showUsageTotals(inspector);
        });
        logger.info("Test 1 passed");
    }
```

Name test methods descriptively to indicate what is being tested (e.g., testInspectorActionsIntegration() for action-level integration).


```
   @Test
    @Tag("IntegrationTest")
    @Order(2)
    public void testInspectorActionsIntegration() {
        assertDoesNotThrow(() -> {
            int maxResults = 10;

            String filterName = "suppress-low-severity-" + System.currentTimeMillis();

            inspectorActions.getAccountStatusAsync().join();

            inspectorActions.enableInspectorAsync(null).join();

            inspectorActions.listFindingsAsync(maxResults, null).join();

            maxResults = 5;
            inspectorActions.listCoverageAsync(maxResults).join();

            String filterARN = inspectorActions.createLowSeverityFilterAsync(filterName,"Suppress low severity findings for demo purposes").join();

            // Assert it returned a valid ARN
            assertNotNull(filterARN, "Filter ARN should not be null");
            assertFalse(filterARN.isBlank(), "Filter ARN should not be empty");

            inspectorActions.listFiltersAsync(10).join();

            inspectorActions.listUsageTotalsAsync(null, 10).join();

            inspectorActions.listCoverageStatisticsAsync().join();

            inspectorActions.deleteFilterAsync(filterARN).join();
        });

        logger.info("Test 2 passed");
    }
```

### Maven dependency management 
Use Maven/POM for dependency management.

 Recommend keeping dependencies up-to-date and following best practices for dependency management. That is, every 3-4 months - update the Java SDK build. 

Metadata for Action examples should contain at minimum the following snippets.

* A snippet to show the action itself within context.
* If more than one variation of the Action is included, use descriptions in the metadata to explain the differences.
    
Metadata for scenario examples should contain the Action class and Scenario that contains the main() that contains the output of the program.