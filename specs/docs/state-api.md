---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs-xcor.paloaltonetworks.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs-xcor.paloaltonetworks.com/llms.txt
> Use this file to discover all available pages before exploring further.

# State API

v1

The State API provides HTTP/JSON REST endpoints for accessing the runtime state of
the Cortex XCOR system.

Use this link to download the raw Swagger specification:
[Download](https://docs-xcor.paloaltonetworks.com/openapi/api_v1_state_swagger.json)

### Security

#### API Key

##### Cortex XCOR API token

An API key is a token that you provide when making API calls. Include the token in a header parameter called
`API-Token`
.

Example:
`API-Token: 123`


## Related topics

- [Operator external APIs](https://docs-xcor.paloaltonetworks.com/integrate/operator-apis.md)
- [ListCloudIntegrations](https://docs-xcor.paloaltonetworks.com/tooling/api-info/definition/operations/ListCloudIntegrations.md)
- [Install the Cortex XCOR Terraform provider](https://docs-xcor.paloaltonetworks.com/tooling/infrastructure/terraform/install.md)
- [CreateCloudIntegration](https://docs-xcor.paloaltonetworks.com/tooling/api-info/definition/operations/CreateCloudIntegration.md)
- [UpdateCloudIntegration](https://docs-xcor.paloaltonetworks.com/tooling/api-info/definition/operations/UpdateCloudIntegration.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
