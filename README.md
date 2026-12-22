# Speedscale for Homebrew

## Test a change locally with proxymock

Record API traffic, mock dependencies and replay the same requests against your change. Compare response bodies to catch regressions even when the status code stays the same.

```sh
brew install speedscale/tap/proxymock
```

Run `proxymock init` once for activation if you don't have Speedscale credentials configured. Follow the [CLI quickstart](https://docs.speedscale.com/proxymock/getting-started/quickstart/quickstart-cli/) or [run a regression test with your coding agent](https://docs.speedscale.com/proxymock/agent-tutorial/regression-test/).

## Manage cloud resources with speedctl

```sh
brew install speedscale/tap/speedctl
```

Use `speedctl` to install Speedscale on Kubernetes or manage cloud resources. Run `speedctl init` if you haven't configured your Speedscale Cloud account. Both tools can [share credentials](https://docs.speedscale.com/getting-started/command-line-tools/#credentials).

## Test the Homebrew wrapper

Run `python3 test/proxymock_wrapper_test.py` with Homebrew on your PATH. The tests evaluate the proxymock formula with isolated installation paths and a fixture executable, then check installation, upgrade, argument forwarding and exit status. They never initialize the installed CLI or change your agent settings or keychain.
