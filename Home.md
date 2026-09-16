# notmyfault documentation

notmyfault is a GitHub Action that remembers how every test behaves on your default branch, then tells each pull request whether a failing test is **new**, **known to be flaky** or **already broken**.

## Start here

- [Live demo](https://github.com/tashikomaaa/notmyfault-demo/pull/1): a real pull request with a new failure, a test already broken on `main` and a flaky test.
- [Getting started](Getting-started): add notmyfault to a workflow in five minutes.
- [Reading the report](Reading-the-report): what each verdict means and what to do about it.

## Guides

- [Quarantine flaky tests](Quarantine-flaky-tests): stop known flaky tests from blocking merges.
- [Test runners](Test-runners): produce JUnit XML with Vitest, Jest, pytest, Go, Maven, Gradle, Rust, Playwright and more.
- [Recipes](Recipes): several suites, monorepos, sharding, matrices, nightly runs, merge queues.

## Reference

- [Configuration](Configuration): every input and output, and when the step fails.
- [How it works](How-it-works): test identity, the history branch, the classification rules and the limits.
- [Permissions and security](Permissions-and-security): tokens, stored data, pull requests from forks.
- [Troubleshooting](Troubleshooting): every warning and error, explained.
- [FAQ](FAQ)

## Contributing

Bug reports, sample JUnit files from runners that misbehave, and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/tashikomaaa/notmyfault/blob/main/CONTRIBUTING.md).
