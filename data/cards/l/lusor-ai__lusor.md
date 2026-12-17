# lusor-ai/lusor

⭐ 256 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/lusor-ai/lusor) · [官网](https://lusor.ai) · 组织维护

**让 AI agent 在真实手机应用上执行任务的 API 与 SDK**

Lusor 提供让 AI agent 操作真实 iPhone/Android 应用（自有手机或云端 Lusor Phone）的 API：用自然语言下发任务，agent 打开应用、点按、输入、滑动，需要时暂停询问用户，并录制每步操作回传。仓库开源 MIT 许可的 TypeScript SDK、示例与应用技能（Markdown 指南）；agent 本体（Lusor Harness）与 MCP 服务器、云端手机为托管服务，开源版 harness 标注为即将发布且未经基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言任务下发，agent 在真实手机应用上点按/输入/滑动并录制全程
- 支持自有 iPhone/Android 或云端 Lusor Phone
- 提供 TypeScript SDK、直接控制（每轮最多 100 动作）、结构化 JSON 输出与 WebRTC 屏幕串流
- MCP 服务器接入 Claude、ChatGPT、Cursor、Codex 等 7 个 AI 应用

## 适用场景

- 让 agent 代我在手机应用上完成登录、操作等任务
- 从自己的代码中调度手机上的应用自动化流程
- 把我的手机接入 Claude/Cursor 等 AI 应用使用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: **The API for AI agents to use real phone apps.** Lusor agents use real apps on a real phone: your own iPhone or An
> L47: |Run agents **from your own code**|The Lusor API and `@lusor/sdk`|Quickstart|
> L48: |Use your phones from **Claude, ChatGPT, Cursor, Codex** and other AI apps|The Lusor MCP server|Power your agent|

## 星数曲线

```mermaid
xychart-beta
    title "lusor-ai/lusor 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 140 --> 435
    line [164, 297, 411, 390, 391, 388, 389]
```

2026-12-09 164 → 2026-12-17 389（+225）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `be421e573a78` · [字段定义](../../DATASET.md)*
