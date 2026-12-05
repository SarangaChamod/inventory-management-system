# ECR publishing without AWS advanced features

The workflow uses an IAM user's access key directly. It does not use OIDC,
`AWS_ROLE_ARN`, an identity provider, or advanced-feature activation.

## One-time setup

1. In AWS IAM, create a dedicated user named `github-ecr-publisher` in account
   `967618591010`, with no console sign-in access. Do not use root credentials.
2. Attach an inline permissions policy using the exact JSON in
   [ecr-publisher-policy.json](ecr-publisher-policy.json). It grants image push
   access only to `inventory-management-system` in `ap-southeast-2`, plus the
   registry authentication permission. Do not attach administrator permissions.
3. Create an access key for this user for an application running outside AWS.
   Store its values directly in the repository's **Settings > Secrets and
   variables > Actions > Repository secrets**:

   | Secret | Value |
   |---|---|
   | `AWS_ACCESS_KEY_ID` | The publisher user's access key ID |
   | `AWS_SECRET_ACCESS_KEY` | Its matching secret access key |
   | `ECR_REPOSITORY` | `inventory-management-system` (name only, no registry URL) |

   Do not paste keys into chat, source files, workflow YAML, or repository variables.
   `AWS_SESSION_TOKEN` is optional only for temporary credentials; leave it unset
   when using this IAM user's access key. Temporary credentials expire and must
   be replaced together with their session token.
4. Keep the existing `SONAR_TOKEN`, `SONAR_ORGANIZATION`, and `SONAR_PROJECT_KEY`
   settings. The region defaults to `ap-southeast-2`; an `AWS_REGION` repository
   variable or secret can override it.
5. On GitHub, open **Actions > Spring Boot DevSecOps CI/CD > Run workflow**, select
   `main`, and run it. Rerunning a job from an older commit still uses that older
   workflow, so start a new run from `main` after the workflow change is pushed.

The workflow validates required settings without printing their values, builds
and scans the Docker image, checks that the credentials belong to the expected
account, logs into ECR, and pushes the image tagged with the Git commit SHA.
Publishing only runs for pushes or manual runs on `main`; pull requests run the
build and SonarCloud checks only. A failed scan prevents publishing.

The resulting image is:

```text
967618591010.dkr.ecr.ap-southeast-2.amazonaws.com/inventory-management-system:<commit-sha>
```

Access keys are persistent credentials: rotate them periodically, keep access
limited to this publisher, and revoke them when the workflow no longer needs them.
The previous `aws-oidc-trust-policy.json` is a historical reference and is not
required for this authentication method.

## References

- [AWS account access options](https://docs.aws.amazon.com/accounts/latest/reference/sign-up-for-aws.html)
- [ECR push permissions](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html)
- [Configure AWS Credentials action](https://github.com/aws-actions/configure-aws-credentials)
