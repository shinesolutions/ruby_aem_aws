# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Add self-hosted Renovate (upgrade-deps-workflow.yaml, renovate.json), run as the organisation's GitHub App for Renovate. It runs once a day on weekdays and opens dependency update PRs before 10am on Fridays (Melbourne time) for the Gemfile, the GitHub Actions, the AEM Platform BuildEnv image, the bundler version and Renovate itself. Its commits are created through the GitHub API, so GitHub signs them and shows them as verified. Security updates stay with Dependabot. PRs aren't merged automatically
- Add CodeQL code scanning workflow and README badge

### Fixed
- Fix CI for Dependabot pull requests, which get no Actions secrets: check out with the workflow's read-only GITHUB_TOKEN instead of a secret token

### Changed
- Upgrade AEM Platform BuildEnv to 6.7.0

## [4.0.3] - 2026-11-18

### Changed
- Stop `make clean` deleting Gemfile.lock, so `make deps` installs the committed gem versions, including Dependabot's lock file fixes
- Speed up CI: skip CI for release tags, same-repo pull requests and version bump commits, cancel superseded branch runs, and add job timeouts
- Make the GitHub Actions workflows' GITHUB_TOKEN read-only
- Upgrade aem-platform-buildenv to 6.6.0, which has RTK 4.4.0
- Upgrade release-action to 2.2.0

### Removed
- Remove the `ChaosMonkey` component and `FullSetStack#chaos_monkey`, because AEM OpenCloud no longer has Chaos Monkey. This is a breaking change for code that still calls `chaos_monkey` #AOC-I231

## [4.0.2] - 2026-10-12

## [4.0.1] - 2026-10-12
### Changed
- Loosen Gem versions for selected gems to fix dependency issues with inspec 7.2.1 (used in other repos)

## [4.0.0] - 2026-10-09
### Changed
- Simplify GitHub Actions release workflows to not use custom action
- Switch publish workflow to use Rubygems.org trusted publisher
- Update build containers to use aem-platform-buildenv 6.x
- Increase min Ruby support to 4.0
- Upgrade dependencies to latest
- Disable inline Naming/PredicateMethod and Style/MapIntoArray
- Improve unit tests by stubbing credential lookups

### Fixed
- Fix release workflows to use SHINEOPENSOURCE_GITHUB_TOKEN instead of SHINEWORKS_GITHUB_TOKEN, matching this repo's original token
- Fix .rtk.json jobs.build.steps property path to use array bracket notation (steps[0] instead of steps.0)
- Fix double coverage check start
- Fix integration test stack prefix type and region key property name

## [3.0.0] - 2023-07-27
### Added
- Added Preview-Publish & Preview-Publish-Dispatcher components

## [2.4.1] - 2023-07-27
### Fixed
- Fixed AWS Cloudwatch client log  events to return non empty response

## [2.4.0] - 2023-05-29
### Changed
- Disabled ELBv2 unit tests until its fixed

### Fixed
- Fixed existing unit tests
- Fixed AWS Cloudwatch client log  events to return non empty response

## [2.3.1] - 2022-09-12

## [2.3.0] - 2022-09-12
### Changed
- Update Gemfile to only install AWS SDK libraries which are needed [#33]
- Update ruby dependencies to most recent version

## [2.2.1] - 2021-12-02
### Fixed
- Fix CloudWatchClient log events retrieval to handle changes in AWS response payload pagination

## [2.2.0] - 2021-11-22
### Added
- Add aws_profile environment variable as a fallback when initialising the client

## [2.1.0] - 2021-11-19
### Added
- Add STS support with session token handling when initialising credential

### Fixed
- Fix typo with secret access key lowercase env var name

## [2.0.1] - 2021-10-06
### Added
- Add publish and release-* GH Actions

### Changed
- Upgrade yard to 0.9.26

## [2.0.0] - 2020-11-24
### Added
- Add exception rescue while describing the tags of an ELB if ELB was deleted in the meantime [#24]

### Changed
- Replaced Classic Load Balancer Client with Application Load Balancer Client [#30]
- Replaced Classic Load Balancer health state verifier with an Application Load Balancer health state verifier  [#30]

## [1.5.0] - 2020-03-01
### Added
- Add new feature to read AWS Region from AWS environment variable `AWS_DEFAULT_REGION` [shinesolutions/inspec-aem-aws#42]
- Add new feature to read AWS Region from AWS environment variable `AWS_REGION` [shinesolutions/inspec-aem-aws#42]

### Changed
- Change expected config parameter `region` to `aws_region` to keep consistency

### Fixed
- Fixed consolidated client connection [#10]
- Fix documentation errors

## [1.4.0] - 2019-08-14
### Changed
- Changed ASG health check to check ec2 instance state code to determine running component instance [#22]
- Add additional skip for instances which do not have state code 16 which represents a running instance
- Upgrade yard to 0.9.20

## [1.3.0] - 2019-05-23
### Added
- Add new component method get_tags

## [1.2.1] - 2019-05-16
### Changed
- Fix empty line after guard clause Rubocop violations

## [1.2.0] - 2019-04-03
### Added
- Add termination feature for Chaos Monkey & Orchestrator

### Removed
- Remove support for Ruby 2.2
- Remove support for Ruby 2.3

## [1.1.0] - 2018-06-13
### Changed
- Update ec2 resource filter to only get running ec2 instances [#17]

## [1.0.0] - 2018-05-22
### Added
- Add AutoScalingGroup health check support

### Changed
- Restructure modules by architectures, components, and clients

## [0.9.3] - 2018-04-23
### Changed
- Reduce frequency of ASG and ELB client calls

## [0.9.2] - 2018-04-16
### Changed
- Handle AutoScalingGroups describe beyond max records by using next token

## [0.9.1] - 2018-04-11
### Added
- Add support for AEM Stack Manager Events
- Add feature to get Dispatcher ELB health state
- Add feature for AWS credential handling
- Add feature to determine AEM Author health state
- Add feature to terminate random/all AEM instance(s)
- Add AWS S3, DynamoDB and SNS client

### Changed
- Fix instance handling while getting health state

## [0.9.0] - 2018-01-11
### Added
- Initial version

[#10]: https://github.com/shinesolutions/ruby_aem_aws/issues/10
[#17]: https://github.com/shinesolutions/ruby_aem_aws/issues/17
[#22]: https://github.com/shinesolutions/ruby_aem_aws/issues/22
[#24]: https://github.com/shinesolutions/ruby_aem_aws/issues/24
[#30]: https://github.com/shinesolutions/ruby_aem_aws/issues/30
[#33]: https://github.com/shinesolutions/ruby_aem_aws/issues/33

[Unreleased]: https://github.com/shinesolutions/ruby_aem_aws/compare/4.0.3...HEAD
[4.0.3]: https://github.com/shinesolutions/ruby_aem_aws/compare/4.0.2...4.0.3
[4.0.2]: https://github.com/shinesolutions/ruby_aem_aws/compare/4.0.1...4.0.2
[4.0.1]: https://github.com/shinesolutions/ruby_aem_aws/compare/4.0.0...4.0.1
[4.0.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/3.0.0...4.0.0
[3.0.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.4.1...3.0.0
[2.4.1]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.4.0...2.4.1
[2.4.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.3.1...2.4.0
[2.3.1]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.3.0...2.3.1
[2.3.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.2.1...2.3.0
[2.2.1]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.2.0...2.2.1
[2.2.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.1.0...2.2.0
[2.1.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.0.1...2.1.0
[2.0.1]: https://github.com/shinesolutions/ruby_aem_aws/compare/2.0.0...2.0.1
[2.0.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/1.5.0...2.0.0
[1.5.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/1.4.0...1.5.0
[1.4.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/1.3.0...1.4.0
[1.3.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/1.2.1...1.3.0
[1.2.1]: https://github.com/shinesolutions/ruby_aem_aws/compare/1.2.0...1.2.1
[1.2.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/1.0.0...1.1.0
[1.0.0]: https://github.com/shinesolutions/ruby_aem_aws/compare/0.9.3...1.0.0
[0.9.3]: https://github.com/shinesolutions/ruby_aem_aws/compare/0.9.2...0.9.3
[0.9.2]: https://github.com/shinesolutions/ruby_aem_aws/compare/0.9.1...0.9.2
[0.9.1]: https://github.com/shinesolutions/ruby_aem_aws/compare/0.9.0...0.9.1
[0.9.0]: https://github.com/shinesolutions/ruby_aem_aws/releases/tag/0.9.0
