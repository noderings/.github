# NodeRings

[NodeRings](https://noderings.com) is a marketplace for VPS providers, founded in 2025. Buyers compare plans from independent hosting providers and manage their servers, DNS and firewalls from one dashboard and one API. Hosted DNS with GeoDNS is included.

This organization holds the official SDKs, infrastructure-as-code providers, DNS integrations, the MCP server and the agent skill.

[Website](https://noderings.com) · [Docs](https://docs.noderings.com) · [MCP server](https://noderings.com/mcp) · [Blog](https://noderings.com/blog) · [For providers](https://noderings.com/for-providers)

## Main tools

| Tool | Repository | Get started |
| --- | --- | --- |
| MCP server | [mcp](https://github.com/noderings/mcp) | Hosted at `https://mcp.noderings.com/mcp`, see [noderings.com/mcp](https://noderings.com/mcp) |
| CLI (for providers) | [cli](https://github.com/noderings/cli) | `brew install noderings/tap/nr` |
| Terraform and OpenTofu | [terraform-provider-noderings](https://github.com/noderings/terraform-provider-noderings) | `source = "noderings/noderings"` |
| Pulumi | [pulumi-noderings](https://github.com/noderings/pulumi-noderings) | `npm install @noderings/pulumi` or `pip install pulumi-noderings` |
| Python SDK | [noderings-python](https://github.com/noderings/noderings-python) | `pip install noderings` |
| JavaScript and TypeScript SDK | [noderings-js](https://github.com/noderings/noderings-js) | `npm install noderings` |
| Go SDK | [noderings-go](https://github.com/noderings/noderings-go) | `go get github.com/noderings/noderings-go` |
| Agent skill | [agent-skill](https://github.com/noderings/agent-skill) | `npx skills add noderings/agent-skill` |
| Deploy on NodeRings badge | [noderings.com/badges](https://noderings.com/badges/deploy-on-noderings.svg) | Link it to `https://noderings.com/deploy/<app>` |

The sections below list every repository by area.

## SDKs and developer tools

- [noderings-go](https://github.com/noderings/noderings-go): official Go SDK
- [noderings-python](https://github.com/noderings/noderings-python): official Python SDK (sync and asyncio)
- [noderings-js](https://github.com/noderings/noderings-js): official JavaScript and TypeScript SDK
- [noderings-benchmark](https://github.com/noderings/noderings-benchmark): single-file Linux benchmark for VPS plans

SDK docs: [docs.noderings.com/docs/client-guides/sdks](https://docs.noderings.com/docs/client-guides/sdks)

## Infrastructure as code and automation

- [terraform-provider-noderings](https://github.com/noderings/terraform-provider-noderings): Terraform and OpenTofu provider
- [pulumi-noderings](https://github.com/noderings/pulumi-noderings): Pulumi provider
- [provider-upjet-noderings](https://github.com/noderings/provider-upjet-noderings): Crossplane provider
- [ansible-collection-noderings](https://github.com/noderings/ansible-collection-noderings): Ansible collection
- [saltext-noderings](https://github.com/noderings/saltext-noderings): Salt extension and Salt Cloud driver
- [puppet-noderings](https://github.com/noderings/puppet-noderings): Puppet and OpenVox module
- [noderings-cookbook](https://github.com/noderings/noderings-cookbook), [knife-noderings](https://github.com/noderings/knife-noderings), [kitchen-noderings](https://github.com/noderings/kitchen-noderings): Chef Infra cookbook, Knife plugin and Test Kitchen driver
- [vagrant-noderings](https://github.com/noderings/vagrant-noderings): Vagrant provider
- [libcloud-noderings](https://github.com/noderings/libcloud-noderings): Apache Libcloud compute and DNS drivers
- [rundeck-noderings-plugin](https://github.com/noderings/rundeck-noderings-plugin): Rundeck plugin
- [n8n-nodes-noderings](https://github.com/noderings/n8n-nodes-noderings): n8n community nodes
- [backstage-plugins](https://github.com/noderings/backstage-plugins): Backstage plugins
- [prometheus-noderings-sd](https://github.com/noderings/prometheus-noderings-sd): Prometheus service discovery

Overview: [noderings.com/blog/integrations](https://noderings.com/blog/integrations)

## DNS integrations

- [certbot-dns-noderings](https://github.com/noderings/certbot-dns-noderings): Certbot DNS-01 plugin
- [octodns-noderings](https://github.com/noderings/octodns-noderings): octoDNS provider
- [external-dns-noderings-webhook](https://github.com/noderings/external-dns-noderings-webhook): ExternalDNS webhook provider
- [cert-manager-webhook-noderings](https://github.com/noderings/cert-manager-webhook-noderings): cert-manager DNS-01 solver

DNS docs: [noderings.com/geodns](https://noderings.com/geodns)

## MCP server, agent skill and AI tools

- [mcp](https://github.com/noderings/mcp): official MCP server and Cursor plugin
- [agent-skill](https://github.com/noderings/agent-skill): agent skill for searching and ordering servers
- [langchain-noderings](https://github.com/noderings/langchain-noderings): LangChain tools
- [noderings-ai-sdk](https://github.com/noderings/noderings-ai-sdk): Vercel AI SDK tools

MCP docs: [noderings.com/mcp](https://noderings.com/mcp)

## For hosting providers

- [cli](https://github.com/noderings/cli): provider CLI that registers the agent on a provider's hypervisor
- [operator](https://github.com/noderings/operator): Kubernetes operator for Proxmox virtual machines
- [prometheus-pterodactyl-exporter](https://github.com/noderings/prometheus-pterodactyl-exporter), [prometheus-solusvm-exporter](https://github.com/noderings/prometheus-solusvm-exporter), [prometheus-virtfusion-exporter](https://github.com/noderings/prometheus-virtfusion-exporter): Prometheus exporters for hosting control panels

## Links

- Website: [noderings.com](https://noderings.com)
- Docs: [docs.noderings.com](https://docs.noderings.com)
- Blog: [noderings.com/blog](https://noderings.com/blog)
- For providers: [noderings.com/for-providers](https://noderings.com/for-providers)
