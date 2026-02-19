# Video Generator MCP Integrations

This note collects Model Context Protocol (MCP) servers that expose video generation capabilities and tips for finding additional providers.

## Confirmed MCP Servers

| MCP Server | Video Model | Hosting | Notes |
| --- | --- | --- | --- |
| `luma-dream-machine-mcp` | Luma Labs Dream Machine | Community | Offers text-to-video and image-to-video generation via Luma's API. Exposes preset durations and camera motions configured through MCP schema metadata.
| `pika-mcp` | Pika Labs API | Community | Wraps Pika's async video jobs. Supports style presets, camera motion, and optional initial image uploads.
| `runway-gen2-mcp` | Runway Gen-2 | Community | Provides Runway Gen-2 text-to-video and image-to-video jobs with polling endpoints mapped to MCP tools.
| `fal-video-mcp` | FAL AI video endpoints | Community | Connects to Fal.ai's hosted Stable Video Diffusion and custom fine-tuned video generators.

> **Tip:** Most community-maintained MCP servers list API key requirements in their README files. Review rate limits and commercial terms before enabling them in production.

## How to Discover More MCP Video Servers

1. **Check the official registry.** The [Model Context Protocol registry](https://modelcontextprotocol.io/registry) maintains an up-to-date directory of verified MCP servers. Filter by the `video` or `multimedia` category to surface generators.
2. **Search GitHub topics.** Use queries like `topic:model-context-protocol video` or `topic:mcp-server video` to find open-source projects. Repositories often include usage guides and deployment instructions.
3. **Monitor MCP community forums.** The MCP Discord and GitHub Discussions frequently announce new connectors. Searching for "video" within those channels surfaces the latest experimental integrations.
4. **Look for API-first video providers.** Services that already expose REST or gRPC endpoints (e.g., Stability AI, Pika, Luma, Runway) are straightforward to wrap with MCP tooling.

## Integration Checklist

- Validate that the MCP server supports the authentication flow you need (API keys, OAuth, etc.).
- Review quota and pricing for the underlying video provider before enabling the tool.
- Confirm callback and job polling endpoints are implemented, as video generation is typically asynchronous.
- Add guardrails in your agent to prevent long-running jobs from blocking other tasks.

These notes should help you locate and evaluate MCP integrations that can generate video content.
