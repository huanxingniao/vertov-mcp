<p align="center">
  <img src="assets/logo.png" width="88" height="88" alt="Vertov Logo" />
</p>

<h1 align="center">Vertov MCP & Agent Skill</h1>

<p align="center">
  <strong>Real-time AI Video Model API Pricing Radar</strong><br />
  Free, zero-auth remote MCP server & Agent Skill tracking per-second API pricing across official, aggregator, and relay channels.
</p>

<p align="center">
  <a href="https://video-model-price-radar.pages.dev/en/">Web Dashboard (EN)</a> ·
  <a href="https://video-model-price-radar.pages.dev/">中文看板</a> ·
  <a href="https://video-model-price-radar.pages.dev/mcp">Live MCP Endpoint</a> ·
  <a href="https://video-model-price-radar.pages.dev/api/prices.json">Public JSON API</a>
</p>

---

## What is Vertov?

**Vertov** tracks real, repeatable retail API pricing (per second of generated video across **480p / 720p / 1080p**) for **10 leading AI video generation models** across **26+ providers** (official APIs, Chinese aggregators, global aggregators, and public relays), with **100+ transparent quotes**—every quote includes its exact calculation formula (`calc`) and a public `source_url`.

**Tracked Models**:
`Wan 3` · `HappyWan` · `Seedance 2.5` · `Seedance 2.0` · `MiniMax H3` · `Kling` · `Kling 4.5` · `Gemini Omni` · `Muse` · `Grok Video`

**Pricing Rule**: Everyday retail pricing (`≤ ¥200` repeatable top-ups). First-order promos, one-time bonuses, and `≥ ¥1000` enterprise/prepaid bundles are excluded.

---

## Quick Start: Remote MCP (No Auth, No Install)

**Endpoint**: `https://video-model-price-radar.pages.dev/mcp`  
**Transport**: Streamable HTTP (`2025-06-18` / `2025-03-26` / `2024-11-05`) · **Auth**: None (public read-only)

### Cursor / Antigravity / Windsurf / Streamable HTTP Clients

```json
{
  "mcpServers": {
    "vertov": {
      "url": "https://video-model-price-radar.pages.dev/mcp"
    }
  }
}
```

### Claude Desktop / stdio-only Clients (via `mcp-remote`)

```json
{
  "mcpServers": {
    "vertov": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://video-model-price-radar.pages.dev/mcp"]
    }
  }
}
```

---

## Quick Start: Agent Skill (`SKILL.md`)

For Claude Code, Codex, OpenClaw, and other Agent Skills-compatible tools:

```bash
npx skills add huanxingniao/vertov-mcp
```

Skill definition: [`skills/vertov-video-pricing/SKILL.md`](skills/vertov-video-pricing/SKILL.md)

---

## Available MCP Tools (4)

| Tool | Description |
|---|---|
| `list_supported_models` | List all tracked AI video models with lowest per-second prices across 480p / 720p / 1080p, exchange rate, update date, and methodology. |
| `find_cheapest_video_api` | Rank cheapest API providers by model, resolution (`480p`/`720p`/`1080p`/`any`), channel type (`official`/`cn_aggregator`/`global_aggregator`/`relay`), and RMB payment support. |
| `compare_model_providers` | Side-by-side comparison of all providers for a specific model & resolution, including `% savings vs. official API`, formulas, and public source links. |
| `estimate_video_cost` | Batch video generation budget estimator (`seconds_per_clip × clip_count`), returning Top 3 cheapest options in CNY & USD and savings vs. official pricing. |

## Available MCP Resources (2)

- `videoprice://prices/latest` (`application/json`) — Complete live pricing dataset (`/api/prices.json`)
- `videoprice://methodology` (`text/markdown`) — Pricing rules, resolution buckets, and verification policy

---

## Example Prompts

- *"What is the cheapest 720p API for Wan 3 right now?"*
- *"Compare all Seedance 2.5 providers at 1080p and show how much I save vs. official."*
- *"Estimate the cost of generating 200 5-second 720p Kling clips with Alipay/WeChat Pay support."*

---

## 中文简介

**Vertov（视频模型底价雷达）** 是一个免鉴权、零依赖的远程 MCP 服务与 Agent Skill，实时追踪 **Wan 3、HappyWan、Seedance 2.5/2.0、可灵 Kling / 4.5、MiniMax H3、Gemini Omni、Muse、Grok Video** 等 10 个视频生成模型在官方、国内聚合、海外聚合与公开中转渠道的**散户真实每秒到手价**（仅收录单次充值 ≤¥200 可复购的常态价，每条报价均附算式与公开出处）。

- 中文网页看板：https://video-model-price-radar.pages.dev/
- 英文网页看板：https://video-model-price-radar.pages.dev/en/
- 反馈报错 / 补充渠道报价：请直接提交 [GitHub Issue](https://github.com/huanxingniao/vertov-mcp/issues)

---

## License

[MIT](LICENSE)
