# Giky API Automation Workflows (n8n, Dify, Make & Postman)

Production-ready automation templates connecting **n8n**, **Dify**, **Make**, and **Postman** to **[Giky API](https://gikyapi.com/)** (**54 live AI image, video, music & 3D generation models**).

## Included Integrations

- **n8n** ([`n8n/gikyapi-video-pipeline.json`](n8n/gikyapi-video-pipeline.json)): Idempotent `POST /v1/tasks` submission + `Wait` + `GET /v1/tasks/{id}` polling workflow using `$env.GIKY_API_KEY` (zero hardcoded secrets).
- **Dify Custom Tool** ([`dify/gikyapi-dify-custom-tool-openapi.yaml`](dify/gikyapi-dify-custom-tool-openapi.yaml)): Ready-to-import OpenAPI 3.1 schema for Dify Tools -> Custom -> Import Schema with Bearer Auth.
- **Postman Collection** ([`postman/Giky-API.postman_collection.json`](postman/Giky-API.postman_collection.json)): Instant model discovery, balance checks, and task tracking.

## Links

- Official Website: https://gikyapi.com/
- Interactive Workflow Templates: https://gikyapi.com/templates/
- Pricing & Calculator: https://gikyapi.com/tools/api-cost-calculator/
- Hosted MCP Server: https://gikyapi.com/mcp-server/
