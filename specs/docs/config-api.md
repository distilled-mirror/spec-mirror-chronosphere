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

# Config API

v1

The Config API provides standard HTTP/JSON REST endpoints for creating, reading,
updating, deleting, and listing configurable Cortex XCOR resources.

Use this link to download the raw Swagger specification:
[Download](https://docs-xcor.paloaltonetworks.com/openapi/api_v1_config_swagger.json)

### Security

#### API Key

##### Cortex XCOR API token

An API key is a token that you provide when making API calls. Include the token in a header parameter called
`API-Token`
.

Example:
`API-Token: 123`


## Related topics

- [Manage service level objectives](https://docs-xcor.paloaltonetworks.com/investigate/alerts/manage-slos.md)
- [DeleteConsumptionConfig](https://docs-xcor.paloaltonetworks.com/tooling/api-info/definition/operations/DeleteConsumptionConfig.md)
- [ReadConsumptionConfig](https://docs-xcor.paloaltonetworks.com/tooling/api-info/definition/operations/ReadConsumptionConfig.md)
- [CreateConsumptionConfig](https://docs-xcor.paloaltonetworks.com/tooling/api-info/definition/operations/CreateConsumptionConfig.md)
- [UpdateConsumptionConfig](https://docs-xcor.paloaltonetworks.com/tooling/api-info/definition/operations/UpdateConsumptionConfig.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
