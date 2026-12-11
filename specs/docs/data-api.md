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

# Data API

v1

The Data API provides HTTP/JSON REST endpoints for reading and writing data to the
Cortex XCOR system.

Use this link to download the raw Swagger specification:
[Download](https://docs-xcor.paloaltonetworks.com/openapi/api_v1_data_swagger.json)

### Security

#### API Key

##### Cortex XCOR API token

An API key is a token that you provide when making API calls. Include the token in a header parameter called
`API-Token`
.

Example:
`API-Token: 123`


## Related topics

- [Telemetry data budgets](https://docs-xcor.paloaltonetworks.com/control/consumption/budgeting.md)
- [Normalize your log data](https://docs-xcor.paloaltonetworks.com/control/shaping/shape-logs/normalize-logs.md)
- [Parse your log data](https://docs-xcor.paloaltonetworks.com/control/shaping/shape-logs/parse-logs.md)
- [Prometheus API overview](https://docs-xcor.paloaltonetworks.com/tooling/prometheus-api.md)
- [Visualize data using dashboards](https://docs-xcor.paloaltonetworks.com/observe/dashboards.md)


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
