<p align="center">
  <img src="assets/logo.png" width="88" height="88" alt="Vertov Logo" />
</p>

<h1 align="center">Vertov MCP & Agent Skill</h1>

<p align="center">
  <strong>Real-time AI Video Model API Pricing Radar & Raw Video Model Verifier</strong><br />
  Free, zero-auth remote MCP server & Agent Skill tracking per-second API pricing across official, aggregator, and relay channels, plus raw API video model verification.
</p>

<p align="center">
  <a href="https://glama.ai/mcp/servers/huanxingniao/vertov-mcp">
    <img width="380" height="200" src="https://glama.ai/mcp/servers/huanxingniao/vertov-mcp/badge" alt="Vertov MCP server" />
  </a>
</p>

<p align="center">
  <a href="https://vertov.cc/en/">Web Dashboard (EN)</a> ·
  <a href="https://vertov.cc/">中文看板</a> ·
  <a href="https://vertov.cc/en/verify/">Model Verifier (EN)</a> ·
  <a href="https://vertov.cc/verify/">模型鉴定</a> ·
  <a href="https://vertov.cc/mcp">Live MCP Endpoint</a> ·
  <a href="https://vertov.cc/api/prices.json">Public JSON API</a>
</p>

---

## What is Vertov?

**Vertov** provides two free, open-access developer utilities for AI video generation APIs:

1. **Real-Time API Pricing Radar**: Tracks real, repeatable retail API pricing (per second of generated video across **480p / 720p / 1080p**) for **10 leading AI video generation models** across **26+ providers** (official APIs, Chinese aggregators, global aggregators, and public relays), with **100+ transparent quotes**—every quote includes its exact calculation formula (`calc`) and a public `source_url`.
   - **Tracked Models**: `Wan 3` · `HappyWan` · `Seedance 2.5` · `Seedance 2.0` · `MiniMax H3` · `Kling` · `Kling 4.5` · `Gemini Omni` · `Muse` · `Grok Video`
   - **Pricing Rule**: Everyday retail pricing (`≤ ¥200` repeatable top-ups). First-order promos, one-time bonuses, and `≥ ¥1000` enterprise/prepaid bundles are excluded.
2. **Raw Video Model Verifier** ([`/en/verify/`](https://vertov.cc/en/verify/) · [`/verify/`](https://vertov.cc/verify/)): Identifies the authentic underlying AI video model of a raw MP4 returned directly by a video API across **14 mainstream video models**, helping detect silent model swaps on third-party relays and flagging re-encoded or stripped files.

---

## Quick Start: Remote MCP (No Auth, No Install)

**Endpoint**: `https://vertov.cc/mcp`  
**Transport**: Streamable HTTP (`2025-06-18` / `2025-03-26` / `2024-11-05`) · **Auth**: None (public read-only)

### Cursor / Antigravity / Windsurf / Streamable HTTP Clients

```json
{
  "mcpServers": {
    "vertov": {
      "url": "https://vertov.cc/mcp"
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
      "args": ["-y", "mcp-remote", "https://vertov.cc/mcp"]
    }
  }
}
```

---

## Try It on Glama

You can view the [Vertov listing on Glama](https://glama.ai/mcp/servers/huanxingniao/vertov-mcp) to:

- Browse all available MCP tools and check server metadata & quality score
- Test the remote endpoint online directly using [MCP Inspector](https://glama.ai/mcp/inspector)

---

## Quick Start: Agent Skill (`SKILL.md`)

For Claude Code, Codex, OpenClaw, and other Agent Skills-compatible tools:

```bash
npx skills add huanxingniao/vertov-mcp
```

Skill definition: [`skills/vertov-video-pricing/SKILL.md`](skills/vertov-video-pricing/SKILL.md)

---

## Available MCP Tools (5)

| Tool | Description |
|---|---|
| `list_supported_models` | List all tracked AI video models with lowest per-second prices across 480p / 720p / 1080p, exchange rate, update date, and methodology. |
| `find_cheapest_video_api` | Rank cheapest API providers by model, resolution (`480p`/`720p`/`1080p`/`any`), channel type (`official`/`cn_aggregator`/`global_aggregator`/`relay`), and RMB payment support. |
| `compare_model_providers` | Side-by-side comparison of all providers for a specific model & resolution, including `% savings vs. official API`, formulas, and public source links. |
| `estimate_video_cost` | Batch video generation budget estimator (`seconds_per_clip × clip_count`), returning Top 3 cheapest options in CNY & USD and savings vs. official pricing. |
| `verify_video_model` | Verify the authentic underlying AI video model of a raw MP4 returned directly by a video API (`video_url`, optional `expected_model`). Covers 14 mainstream video models via lightweight HTTP Range probing (`≤ 512 KB`) and flags re-encoded or stripped files. |

## Available MCP Resources (2)

- `videoprice://prices/latest` (`application/json`) — Complete live pricing dataset (`/api/prices.json`)
- `videoprice://methodology` (`text/markdown`) — Pricing rules, resolution buckets, and verification policy

---

## Example Prompts

- *"What is the cheapest 720p API for Wan 3 right now?"*
- *"Compare all Seedance 2.5 providers at 1080p and show how much I save vs. official."*
- *"Estimate the cost of generating 200 5-second 720p Kling clips with Alipay/WeChat Pay support."*
- *"Verify whether this raw API MP4 URL was actually generated by Seedance 2.0 or swapped by a relay."*

---

## 中文简介

**Vertov（视频模型底价雷达 & 模型鉴定）** 是一个免鉴权、零依赖的远程 MCP 服务与 Agent Skill：

- **API 底价雷达**：实时追踪 **Wan 3、HappyWan、Seedance 2.5/2.0、可灵 Kling / 4.5、MiniMax H3、Gemini Omni、Muse、Grok Video** 等 10 个视频生成模型在官方、国内聚合、海外聚合与公开中转渠道的**散户真实每秒到手价**（仅收录单次充值 ≤¥200 可复购的常态价，每条报价均附算式与公开出处）。
- **原片模型鉴定**：支持识别 **14 个主流视频生成模型** 的 API 直出原片，排查中转渠道偷换模型或降档问题，并对经过二次转码的视频自动提示「疑似被中间编码过」。网页端本地解析无需上传视频文件，同时支持远程直链与 MCP 工具 `verify_video_model` 一键验真。

- 中文网页看板：https://vertov.cc/
- 英文网页看板：https://vertov.cc/en/
- 模型鉴定（中文 / EN）：https://vertov.cc/verify/ · https://vertov.cc/en/verify/
- 反馈报错 / 补充渠道报价：请直接提交 [GitHub Issue](https://github.com/huanxingniao/vertov-mcp/issues)

---

## License

[MIT](LICENSE)
