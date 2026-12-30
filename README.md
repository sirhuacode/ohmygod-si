<p align="center">
  <img src="https://ohmygod.si/icons/pwa-512.png" alt="ohmygod.si logo" width="120" height="120">
</p>

# ohmygod-si

ohmygod.si — Daily OMG Moments in Superintelligence.

An auto-curated, multi-source clustered, community-ranked superintelligence news radar: same-event coverage from many sources is clustered into one story brief, then ranked with community votes (OMG / Doom / Hype). The site also tracks rising open-source AI projects and model benchmarks (`/models`, `/opensource`).

This repository contains only the MCP server metadata (`server.json`) for directory / registry listings. The hosted MCP server itself runs at the endpoint below — there is no local code to install and no API key required.

## MCP server

- Endpoint: `https://ohmygod.si/api/mcp` (Streamable HTTP, JSON-RPC 2.0)
- Homepage: https://ohmygod.si
- Agent guide: https://ohmygod.si/agent

### Tools

| Tool | What it does |
|------|--------------|
| `get_top_signals` | Get top-ranked Superintelligence news signals from ohmygod.si, optionally filtered by tab (today, week, si, developing, overhyped), category, and language. |
| `search_stories` | Full-text search across ohmygod.si bilingual superintelligence news stories (supports English and Chinese keywords, models, labs, and tags). |
| `get_story_detail` | Retrieve the full bilingual executive brief, key facts, engineering impact, community pulse, and clustered source timeline for a story by its slug. |
| `get_overhyped` | Get the top community-flagged overhyped / low-signal superintelligence announcements (BS Detector) ranked by Hype vote ratio. |

### Client config example

```json
{
  "mcpServers": {
    "ohmygod": {
      "type": "streamable-http",
      "url": "https://ohmygod.si/api/mcp"
    }
  }
}
```

### Example prompts

- What are today's top superintelligence signals?
- Search ohmygod stories about open-source model releases
- Which announcements are being flagged as overhyped today?

## Machine-readable feeds

- LLM index: https://ohmygod.si/llms.txt
- OpenAPI spec: https://ohmygod.si/openapi-v1.json
- RSS: https://ohmygod.si/rss.xml
- Public signal feed API: `https://ohmygod.si/api/v1/feed?tab=today&lang=en&limit=20`
- Agent search endpoint: `https://ohmygod.si/.well-known/search?q={query}`

---

## 中文说明

ohmygod.si —— 每日超级智能 OMG 时刻。

本站自动聚合多来源信息，将同一事件的多篇报道聚类为一篇故事简报，并由社区投票（OMG / Doom / Hype）排序；同时收录上升中的开源 AI 项目与模型榜单（`/models`、`/opensource`）。

本仓库仅存放 MCP 服务器元数据（`server.json`），供目录 / 注册表收录使用。MCP 服务本身托管运行在下方端点，无需本地安装代码、无需 API Key。

### MCP 服务

- 端点：`https://ohmygod.si/api/mcp`（Streamable HTTP，JSON-RPC 2.0）
- 主页：https://ohmygod.si
- Agent 使用指南：https://ohmygod.si/agent

### 工具列表

| 工具 | 功能 |
|------|------|
| `get_top_signals` | 获取 ohmygod.si 排名最高的超级智能新闻信号，可按页签（今日、本周、SI 信号、发展中、过度炒作）、类别与语言过滤。 |
| `search_stories` | 在 ohmygod.si 双语超级智能故事库中全文搜索（支持中英文关键词、模型、实验室与标签）。 |
| `get_story_detail` | 按故事 slug 获取双语执行简报、关键事实、工程影响、社区脉冲与聚类来源时间线。 |
| `get_overhyped` | 获取社区投票标记为过度炒作 / 低信号的超级智能公告（BS 探测器），按 Hype 得票比排序。 |

### 客户端配置示例

```json
{
  "mcpServers": {
    "ohmygod": {
      "type": "streamable-http",
      "url": "https://ohmygod.si/api/mcp"
    }
  }
}
```

### 示例提问

- 今天排名最高的超级智能信号是什么？
- 搜索一下 ohmygod 关于开源模型发布的故事
- 今天哪些公告被社区标记为过度炒作了？

### 机器可读 Feed

- LLM 索引：https://ohmygod.si/llms.txt
- OpenAPI 规范：https://ohmygod.si/openapi-v1.json
- RSS：https://ohmygod.si/rss.xml
- 公开信号 Feed API：`https://ohmygod.si/api/v1/feed?tab=today&lang=en&limit=20`
- Agent 搜索端点：`https://ohmygod.si/.well-known/search?q={query}`
