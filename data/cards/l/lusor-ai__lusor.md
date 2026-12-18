# lusor-ai/lusor

⭐ 261 · TypeScript · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/lusor-ai/lusor) · [官网](https://lusor.ai) · 组织维护

**把 iOS/Android 应用变成 agent 可用数据的自动化工具**

在真实或云端手机上抓取、爬取并操作移动应用数据：已知流程用确定性 page.* 脚本执行，界面变化时回退到 Pi agent。底层运行于 Pi coding agent runtime，通过 InteractEngine 连接编码 agent、SDK 与 CLI。可通过 MCP 服务器接入 Claude Code、Cursor 等 AI 应用；提供 App Skills 与可运行的 Kits，含人工审批暂停门与输出 Schema。仓库部分能力（如 Lusor Cloud 托管手机、Vault）依赖云服务，开源 CLI 本身未做基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性 page.* 脚本 + 屏幕变化时 Pi agent 回退的分级执行
- 通过 MCP 服务器接入 Claude Code、Codex、Cursor、ChatGPT 等 AI 应用
- App Skills 与 Kits 两层 MIT 许可的知识/任务包，含输出 JSON Schema 与暂停门
- 支持本地真机（adb/WDA）与云端托管 Android/iPhone

## 适用场景

- 让 coding agent 操作手机 App 抓取商品价格、房源等信息
- 对移动应用流程做自动化 QA 验证
- 在真机或云手机上批量采集应用数据并输出结构化 JSON

## 场景标签

`GUI 自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L18: Lusor runs on the Pi coding agent runtime (`@earendil-works/pi-coding-agent`). One shared `InteractEngine` narrow w
> L65: Connect your phones to AI apps over the Lusor MCP server at `https://mcp.lusor.ai/mcp` (you sign in with your Lusor
> L120: - **Deterministic scripts plus agent fallback.** Use `page.*` code turns with generational `{ ref, seq }` refs whe

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/lusor 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 140 --> 435
    line [164, 297, 411, 390, 391, 388, 389, 256]
```

2026-12-09 164 → 2026-12-18 256（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `098abf413064` · [字段定义](../../DATASET.md)*
