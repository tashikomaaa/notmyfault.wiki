# notmyfault documentation

<p align="center">
  <img alt="notmyfault: it's not your fault. The croissant mascot holds a verdict sheet reading &quot;Not your fault&quot;." src="https://github.com/tashikomaaa/notmyfault/raw/main/docs/assets/banner.jpg">
</p>

notmyfault is a GitHub Action, also available for GitLab CI/CD, that remembers how every test behaves on your default branch, then tells each pull request whether a failing test is **new**, **known to be flaky** or **already broken**.

<p align="center">
  <img alt="Three-panel comic. A developer panics in front of a red build. The croissant mascot rushes in with the test's history in a notebook. The croissant points out &quot;flaky&quot; and the developer relaxes with a coffee." src="https://github.com/tashikomaaa/notmyfault/raw/main/docs/assets/comic-strip.jpg">
</p>

## Start here

- [Live demo](https://github.com/tashikomaaa/notmyfault-demo/pulls): real pull requests showing every verdict, see [Live examples](Reading-the-report#live-examples).
- [Getting started](Getting-started): add notmyfault to a workflow in five minutes.
- [GitLab CI/CD](GitLab-CI-CD): the same on GitLab, with merge request comments and the Code Quality widget.
- [Forgejo and Gitea Actions](Forgejo-and-Gitea-Actions): the same action, in their GitHub-compatible workflows.
- [Any other CI system](Any-other-CI-system): Jenkins, CircleCI, Buildkite and others, with Node.js and git.
- [Reading the report](Reading-the-report): what each verdict means and what to do about it.

<p align="center">
  <a href="Reading-the-report#new-failure"><img alt="New failure" src="https://github.com/tashikomaaa/notmyfault/raw/main/docs/assets/verdict-new.png" width="88"></a>
  <a href="Reading-the-report#suspect"><img alt="Suspect" src="https://github.com/tashikomaaa/notmyfault/raw/main/docs/assets/verdict-suspect.png" width="88"></a>
  <a href="Reading-the-report#already-failing"><img alt="Already failing" src="https://github.com/tashikomaaa/notmyfault/raw/main/docs/assets/verdict-broken.png" width="88"></a>
  <a href="Reading-the-report#known-flaky--probably-flaky"><img alt="Known flaky or probably flaky" src="https://github.com/tashikomaaa/notmyfault/raw/main/docs/assets/verdict-flaky.png" width="88"></a>
  <a href="Reading-the-report#the-headline"><img alt="All tests passed" src="https://github.com/tashikomaaa/notmyfault/raw/main/docs/assets/verdict-passed.png" width="88"></a>
</p>

## Guides

- [Quarantine flaky tests](Quarantine-flaky-tests): stop known flaky tests from blocking merges.
- [Test runners](Test-runners): produce JUnit XML with Vitest, Jest, pytest, Go, Maven, Gradle, Rust, Playwright and more.
- [Recipes](Recipes): several suites, monorepos, sharding, matrices, nightly runs, merge queues.
- [Dashboard across repositories](Dashboard-across-repositories): rank the unreliable tests of several repositories in one page.

## Reference

- [Configuration](Configuration): every input and output, and when the step fails.
- [How it works](How-it-works): test identity, the history branch, the classification rules and the limits.
- [Permissions and security](Permissions-and-security): tokens, stored data, pull requests from forks.
- [Troubleshooting](Troubleshooting): every warning and error, explained.
- [FAQ](FAQ)

## Contributing

Bug reports, sample JUnit files from runners that misbehave, and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/tashikomaaa/notmyfault/blob/main/CONTRIBUTING.md).
