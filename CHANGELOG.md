# CHANGELOG

## Emoji Cheatsheet
- :pencil2: doc updates
- :bug: when fixing a bug
- :rocket: when making general improvements
- :white_check_mark: when adding tests
- :arrow_up: when upgrading dependencies
- :tada: when adding new features

## Version History

### Pending Release

### v1.19.0 - 2026-12-04

- :tada: Add `ELB-TLS-1-2-Minimum` rule ensuring Load Balancer HTTPS/TLS Listeners use a TLS 1.2 or higher Security Policy

### v1.18.0 - 2026-11-24

- :rocket: Migrate Lambda functions & CloudFormation templates to TypeScript 7, compiled to `dist/` via `npm run build`
- :rocket: Replace ESLint with type-aware OXLint
- :bug: Restore the Lambda `-errors` alarm which was overwritten by a duplicate resource key & alarm when errors are present
- :bug: Fix `-no-invocations` alarm never firing by treating missing data as breaching
- :bug: Paginate Config Rule listing so urgent rules beyond the first page are checked
- :rocket: Scope Required Tags remediation `ec2:CreateTags` permission to Volumes & Network Interfaces
- :white_check_mark: Add template tests and a Test GitHub Action
- :arrow_up: Update GitHub Action versions

### v1.17.0

- :arrow_up: Update Core Deps
- :arrow_up: Update Node@22 runtime to 24

### v1.16.0

- :rocket: Use single SNS topic for all rules

### v1.15.0

- :rocket: Automatically remediate ENI & Volume tags

### v1.14.0

- :rocket: Update to Node@22 due to retirement of Node@18 runtime

### v1.13.1

- :arrow_up: Update Core Deps

### v1.13.0

- :tada: Add and enforce ECS Execute Enabled = true check

### v1.12.0

- :rocket: Fix error in Cloudformation-Drift subject call

### v1.11.0

- :rocket: Avoid publishing empty batch messages

### v1.10.0

- :rocket: Ignore ENI resources in the Required Tags rule as AWS currently doesn't propagate ALB tags to ENIs, resulting in significant alarm fatigue

### v1.9.2

- :bug: Fix logging

### v1.9.1

- :bug: Fix premature exit of Rule iteration

### v1.9.0

- :rocket: Enable `Certificate-Expiration` Rule & Urgent Alarms

### v1.8.0

- :rocket: Enabled `Cloudformation-Drift` Urgent Alarms

### v1.7.0

- :rocket: Add `ReadOnlyAccess` ManagedPolicyArn to CloudFormation Drift Policy

### v1.6.0

- :rocket: Add enabled rules as CloudFormation Drift isn't ready for prime time
- :bug: Fix submission ID to be compliant

### v1.5.0

- :rocket: Include AWSBasicExecution role to get CloudWatch Logs
- :arrow_up: Update Core Deps

### v1.4.0

- :rocket: Prefix Policy & Role with region to avoid errors when deploying to multiple regions

### v1.3.0

- :rocket: More resilient Error handling in lambda function

### v1.2.0

- :rocket: Update detection to hourly

### v1.1.0

- :tada: Enable Cloudformation Drift Detection Rules

### v1.0.1

- :rocket: Add `private: true`

### v1.0.0

- :rocket: Initial Commit with Tagging Rules

