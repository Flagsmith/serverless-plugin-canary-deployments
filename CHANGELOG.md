# Changelog

## [2.0.3](https://github.com/Flagsmith/serverless-plugin-canary-deployments/compare/v2.0.2...v2.0.3) (2026-12-04)


### CI

* Pin GitHub Actions to commit SHAs ([#114](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/114)) ([b4b4dbe](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/b4b4dbe3ccde99c453aa58939952fddc9fbebd8c))
* Publish from a protected npm environment ([#116](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/116)) ([b5b3127](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/b5b3127df6acd0c057b24401777ac2cb093fd4d5))

## [2.0.2](https://github.com/Flagsmith/serverless-plugin-canary-deployments/compare/v2.0.1...v2.0.2) (2026-12-01)


### Other

* **deps-dev:** bump brace-expansion from 1.1.18 to 1.1.21 ([#107](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/107)) ([85caf2d](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/85caf2dc6d385c0e23bf50b44f1f2046c4dd7332))
* **deps-dev:** bump fast-uri from 3.1.8 to 3.1.9 ([#108](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/108)) ([9182785](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/9182785f794ced695b38d4c5e0937c2feae59eac))
* **deps-dev:** bump serialize-javascript from 7.0.6 to 7.1.4 ([#111](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/111)) ([7c63184](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/7c63184d6cb9629e9836bd785d1ecaa393498d1e))
* **deps-dev:** bump undici from 7.29.0 to 7.30.1 ([#109](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/109)) ([efda144](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/efda1440ff300fe71fd060ff284d3ffe836404e9))
* remove release-please workflow ([#112](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/112)) ([7cc21fd](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/7cc21fdec2963b44fff0d6a397aad20e17d137b6))

## [2.0.1](https://github.com/Flagsmith/serverless-plugin-canary-deployments/compare/v2.0.0...v2.0.1) (2026-09-29)


### Bug Fixes

* Removing alarms from `deploymentSettings` doesn't detach them from the CodeDeploy deployment group ([#104](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/104)) ([b10c524](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/b10c5240da58be5fb6c4db1535d5b3acf526a1b0))


### Other

* **deps-dev:** bump fast-uri from 3.1.6 to 3.1.8 ([#102](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/102)) ([e5a22b8](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/e5a22b8b14d5832d0728527708205988e4f3bce9))

## [2.0.0](https://github.com/Flagsmith/serverless-plugin-canary-deployments/compare/v1.1.0...v2.0.0) (2026-08-28)


### ⚠ BREAKING CHANGES

* minimum supported Node version is now 20. Consumers on Node 18 will see an EBADENGINE warning on install.

### Dependency Updates

* Bump osls to 4 and fast-uri to 3.1.6 ([#100](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/100)) ([a68c978](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/a68c978b0cab089418b3499b3fff3275f555afc8))
* Fix serialize-javascript RCE and bump minimum Node to 20 ([#93](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/93)) ([7ef1376](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/7ef1376218e646ae7c12a69753a10f9424efe891))


### Other

* **deps-dev:** bump brace-expansion from 1.1.15 to 1.1.18 ([#99](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/99)) ([957a54c](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/957a54c39b40be3030cae359b78f996a873a6acf))
* **deps-dev:** bump fast-uri from 3.1.0 to 3.1.2 ([#84](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/84)) ([e62daab](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/e62daab0097cee23ec7f206d84237f5f7f2a111c))
* **deps-dev:** bump form-data from 4.0.5 to 4.0.6 ([#90](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/90)) ([27973a4](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/27973a43c9524bf8a23a6ba2f3e47101a374e4d5))
* **deps-dev:** bump js-yaml from 3.14.1 to 3.14.2 ([#91](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/91)) ([8e11418](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/8e114186aed192fdc9dd260ee204615e3a66c094))
* **deps-dev:** bump js-yaml from 3.14.2 to 3.15.2 ([#101](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/101)) ([18c4b03](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/18c4b03311a14088c462e495a4d6097fc4120e9b))
* **deps-dev:** bump qs from 6.14.2 to 6.15.2 ([#87](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/87)) ([3ec1fd2](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/3ec1fd22279fb93d12819a8b033dc05f5b1b782e))
* **deps-dev:** bump undici from 7.28.0 to 7.29.0 ([#96](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/96)) ([6a82f13](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/6a82f136c4f3470cc3e65feb79b86a5e57171555))
* **deps-dev:** replace serverless@3 with osls@3 to drop vulnerable tar ([#92](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/92)) ([f9b119c](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/f9b119c911d1e856e9cfd586b5bb0001741ca100))

## [1.1.0](https://github.com/Flagsmith/serverless-plugin-canary-deployments/compare/v1.0.0...v1.1.0) (2026-05-07)


### Features

* Support Metric Math alarms ([#63](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/63)) ([d0b9264](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/d0b92640a9633a103403831dd51c6a370de667ae))


### Bug Fixes

* Hardcoded partition component in ARNs ([#75](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/75)) ([f52570a](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/f52570a28cfae676a73f3032109036918624fda1))


### CI

* integrate release-please and align Dependabot prefix ([#81](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/81)) ([8f22d76](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/8f22d766950e157f09ecece4460601c614f7f415))


### Other

* **deps-dev:** bump axios from 1.13.2 to 1.15.0 ([#73](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/73)) ([715c117](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/715c117395513b57943f8c2a1834c23caa470b1e))
* **deps-dev:** bump axios from 1.15.0 to 1.16.0 ([#77](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/77)) ([94e26cc](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/94e26cc8679b87a70a9c388d4d72bd1e85614e1c))
* **deps-dev:** bump flatted from 3.3.3 to 3.4.2 ([#68](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/68)) ([9376bda](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/9376bdadc98be18b884293ce3d511b0e56cd174b))
* **deps-dev:** bump follow-redirects from 1.15.11 to 1.16.0 ([#74](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/74)) ([87fbb8a](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/87fbb8a27989ce0b526a7c11cfdee7af4add6d44))
* **deps-dev:** bump minimatch from 3.1.2 to 3.1.5 ([#61](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/61)) ([f35ed8c](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/f35ed8c1652ddde473a0444d4f6ee5dc83685fb6))
* **deps-dev:** bump picomatch from 2.3.1 to 2.3.2 ([#71](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/71)) ([2089a68](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/2089a6829ba9a5698a756b1d04fa2c295309d768))
* **deps-dev:** bump qs from 6.14.1 to 6.14.2 ([#58](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/58)) ([7089076](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/7089076c12d6e1ee2ae2e57162111e10bda11024))
* **deps-dev:** bump simple-git from 3.30.0 to 3.33.0 ([#65](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/65)) ([1c9b1cc](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/1c9b1cc222451285a12f9ae381f8c7338c962cdc))
* **deps-dev:** bump simple-git from 3.33.0 to 3.36.0 ([#78](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/78)) ([ddb501f](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/ddb501f716b47c5fc5cea0437b2065700929d3d1))
* **deps:** bump fast-xml-parser and @aws-sdk/xml-builder ([#79](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/79)) ([c742c4c](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/c742c4c0aedb00f74831fc81733dc047cab3e083))
* **deps:** bump fast-xml-parser, @aws-sdk/client-api-gateway, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-eventbridge, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-cloudformation and @aws-sdk/client-sts ([#69](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/69)) ([c1a9145](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/c1a91456360db022ddf34422fc47152d0fe084e2))
* **deps:** bump lodash from 4.17.23 to 4.18.1 ([#72](https://github.com/Flagsmith/serverless-plugin-canary-deployments/issues/72)) ([b6f6ae7](https://github.com/Flagsmith/serverless-plugin-canary-deployments/commit/b6f6ae743bd085391bddca0cb9751e706656887c))

## 0.8.0 (11.04.2022)
- Add support for AppSync #144

## 0.7.1 (14.11.2021)
- Truncate deployment group name to 100 characters #139
- Add lambda permission to support function name ref #141

## 0.7.0 (09.09.2021)
- Generate a Deployment Group Name in the format of ${stackName}-${logicalId} to avoid a circular dependency when used with the aws-alerts plugin #135

## 0.6.0 (31.03.2021)
- Add config validator #102
- Replace deprecated AWS managed policy for codedeploy #116

## 0.5.0 (09.02.2021)
- Add support for API Gateway v2 #72
- Update CodeDeploy default policy to AWSCodeDeployRoleForLambdaLimited #98
- Add support for IAM permissions boundaries #99
- Patch in CodeDeploy permissions for hooks #110

## 0.4.8 (28.07.2019)
- Add support for IoT rules

## 0.4.7 (01.04.2019)
- Add support for CloudWatch Logs events
- Add support for SNS Subscriptions with filter policies

## 0.4.6 (14.02.2019)
- Add support for CloudWatch Events

## 0.4.5 (14.01.2019)
- Allow configuring CodeDeploy triggers

## 0.4.4 (12.12.2018)
- Add compatibility with `serverless-plugin-split-stacks`

## 0.4.3 (21.10.2018)
- Allow referencing alarms by their name

## 0.4.2 (18.04.2018)
- Add configuration for enabling canary deployments on a per stage basis

## 0.4.1 (16.04.2018)
- Add configurable Role for CodeDeploy

## 0.4.0 (09.04.2018)
- Add support for S3 events
- Fix bug that prevented `custom` section in `serverless.yml` to be empty

## 0.3.1 (20.03.2018)
- Fix bug that prevented setting deployment preferences without hooks

## 0.3.0 (13.03.2018)
- Support for SNS events

## 0.2.0 (08.03.2018)
- Support for Stream based events (Kinesis and DynamoDB Streams)
- Add end-to-end tests

## 0.1.0 (24.02.2018)
- Add alias for Lambda functions with deployment settings
- Replace reference to Lambda function `$Latest` version for alias in API Gateway Methods
- Add CodeDeploy support for Lambda gradual deployments
- Add support for traffic shifting hooks
- Add support for CodeDeploy alarms
- Add usage example
