# PR creator responsiblities for team members
* for handling externally created PRs, see the section at the bottom of this page

1. Create a Cloud Build on your DevDesktop before you create the PR. This enables you and the reviewers to see the content as it will be published. For more information, see [Building and verifying examples](https://w.amazon.com/bin/view/AWSDocs/CodeExamples/Team/SOS/#HBuildingandverifyingexamples).  

2. Create the PR in the `aws-code-examples` repo on GitHub. Make sure everything in the issue is completed to the best of your knowledge before the PR is made. Create 'draft' PRs only in your local environment or your personal GitHub fork.

3. When you create a PR, do the following:

>  1. Attach it to the issue it addresses. For more information, see [Linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue).

>  2. Move it to the **Review** pipeline on the ZenHub board for the [Code examples GitHub repo](https://github.com/awsdocs/aws-doc-sdk-examples).

>  3. Assign test reviewer (@beqqrry), code reviewer (the current OnCall dev, see [OnCall roster](https://oncall.corp.amazon.com/#/view/aws-sdks-tools-docs-primary/schedule)), and text editor (@lkdavies) as reviewers in GitHub. For more information, see [Requesting a pull request review](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/requesting-a-pull-request-review).

>  4. Notify the test reviewer and code reviewer via Slack. Email the text editor (kellebre@amazon.com (lkdavies in GitHub)).
 
>  5. Share the Cloud Build with the code reviewer and the text editor.

> 6. The oncall-reviewer checks the Cloud Build on your DevDesktop, ensuring:
 * links work and go to the right-placecode is up to team standards
 * acceptance criteria have been met to the definition of done
 * when all is correct, the oncall-reviewer uses the `Approve` feature of GitHub. Otherwise, needed changes can be requested using the `Request changes` feature on GitHub.
​​​​​​​​​​​​​​
> 7. Text editor suggests changed via the `Request changes` feature of GitHub. Assignee/owner of the PR will make the changes and add status/has-text-review when complete.

> 8. Test reviewer reviews tests for standards, then adds **status/has-testing-review** label when tests are accepted.

**Note**: If there are significant changes required, the author should move it back to **In Progress**.

> 9. PR creator makes any necessary changes and moves the PR to the Done pipeline, then notifies the OnCall dev that PR is ready for merge.

> 10. The current OnCall decides which PR in the **Done** pipeline to merge next and double checks that it has a successful OnCall review, has a text edit if necessary, and has a test review if necessary. If any of these things appear missing, the OnCall follows up with the PR owner. If significant changes still need to be made in order to merge the PR, it should be moved back to the **Review** pipeline.

**Note**: The text editor doesn't re-review text after requesting changes. This can cause their status on GitHub to be orange when PR is merged. There only needs to be at least one team member's green checkmark to merge the PR.

# Externally created PRs
> 1. The oncall will review unassigned external PRs and assign them to the appropriate team members based on language(s) used in the PR.

> 2. PRs are moved to the Review column in ZenHub.

> 3. Assigned team members review the PR for quality, value, and standards. Any problems with the PR are assigned to the author. It's a good idea to @tag the author in the comment.

> 4. Once the PR conforms to our standards and has passed review, it is moved to the Done column. The oncall gives it a once over before merging.
