# benar-action-demo

[![Customer promises](https://github.com/PugarHuda/benar-action-demo/actions/workflows/promises.yml/badge.svg)](https://github.com/PugarHuda/benar-action-demo/actions/workflows/promises.yml)

A small example of the [Benar](https://github.com/PugarHuda/benar) GitHub Action on a repository other than Benar's own.

- `benar.rego` is the policy Benar downloads from its Promises tab: the regions, vendors and TLS versions that the sample company Lumen Analytics promised its customers in writing.
- `infra/main.tf` keeps to those promises, so the check on `main` passes.
- The open pull request moves the bucket to `us-east-1`, switches the load balancer to a TLS 1.0 policy and adds a Datadog monitor. The check fails, names each promise on the line that breaks it, and sends the failures to code scanning.

The promises and the company are fictional.
