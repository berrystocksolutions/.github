# Berrystock Solutions

Berrystock Solutions is an independent UK enterprise cloud, network and security engineering consultancy serving UK, European and North American organisations.

We support existing technology teams on remote project, fractional and fixed-scope engagements across cloud networking, Cloudflare edge security, AWS/Azure infrastructure and governed enterprise MCP integration.

## Explore the engineering

- [Infrastructure MCP Server](https://github.com/berkeleyo/infrastructure-mcp-server): read-only infrastructure discovery and bounded network diagnostics, with [Ansible](https://github.com/berkeleyo/infrastructure-mcp-server/releases/tag/ansible-v0.1.0), [OpenTofu](https://github.com/berkeleyo/infrastructure-mcp-server/tree/main/examples/opentofu) and [Agentgateway](https://github.com/berkeleyo/infrastructure-mcp-server/blob/main/docs/AGENTGATEWAY.md) examples.
- [Enterprise Integration Engine](https://github.com/berrystocksolutions/enterprise-integration-engine): governed workflow and integration examples, including synthetic [A2A](https://github.com/berrystocksolutions/enterprise-integration-engine/tree/main/examples/a2a), [OpenTelemetry](https://github.com/berrystocksolutions/enterprise-integration-engine/tree/main/examples/observability) and [OPA](https://github.com/berrystocksolutions/enterprise-integration-engine/tree/main/examples/authorization) demonstrations.
- [Multi-Vendor Infrastructure Automation](https://github.com/berrystocksolutions/multi-vendor-infrastructure-automation): read-only inventory and drift analysis, tested end to end using offline fixtures.
- [ITSM approval policy example on Artifact Hub](https://artifacthub.io/packages/opa/berrystock-itsm-opa/itsm-approval-example): a standalone OPA policy and tests using synthetic tenant and approval data.
- [Engineering evidence and limitations](https://berrystocksolutions.co.uk/engineering/): tested examples, reference architectures and their boundaries.

For practical walkthroughs, see [read-only MCP security boundaries](https://berrystocksolutions.co.uk/engineering/read-only-infrastructure-mcp/) and [testing OPA approval policies](https://berrystocksolutions.co.uk/engineering/opa-approval-policy/).

These are independently authored examples, not customer case studies or evidence of vendor partnerships. Offline fixtures and simulated integrations are identified in the project documentation; live integrations require separate validation.

## Install the infrastructure MCP server

The [PyPI package](https://pypi.org/project/infrastructure-mcp-server/0.1.0/) installs the server and its pinned [multi-vendor automation dependency](https://pypi.org/project/multi-vendor-infrastructure-automation/0.1.0/):

```sh
python -m pip install 'infrastructure-mcp-server==0.1.0'
```

For example configuration and the stdio security boundaries, see the [release instructions](https://github.com/berkeleyo/infrastructure-mcp-server/tree/release/pypi-0.1.0#install-and-run). The package is not a hosted service.

## Try the policy example locally

With the open-source [OPA CLI](https://www.openpolicyagent.org/docs/#running-opa) installed:

```sh
git clone https://github.com/berrystocksolutions/enterprise-integration-engine.git
cd enterprise-integration-engine
git checkout 9230734d82ddae58db9ea22f391d64e210f00f9e
opa test examples/authorization -v
```

The policy does not verify identities or approvals and is not connected to the engine. See its [security boundaries](https://github.com/berrystocksolutions/enterprise-integration-engine/tree/main/examples/authorization#security-and-deployment-boundaries) before considering production use.

## Work with us

Explore [enterprise MCP integration](https://berrystocksolutions.co.uk/mcp-integration/), [cloud networking](https://berrystocksolutions.co.uk/cloud-networking/) and [Cloudflare and AI security](https://berrystocksolutions.co.uk/cloudflare-ai-security/), or [discuss a scoped project](https://berrystocksolutions.co.uk/contact/).

Technical work is published by [Berkeley Orogodo](https://github.com/berkeleyo). Berrystock Solutions is the trading name of BERRYSTOCK ENTERPRISE SOLUTIONS LTD.
