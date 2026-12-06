# rinbayconra1977/mit-institute-free-ai-api

⭐ 877 · MIT · 推送 2026-12-04 · [GitHub](https://github.com/rinbayconra1977/mit-institute-free-ai-api) · 个人维护

**声称由 MIT 提供的免费 OpenAI 兼容 API 网关，聚合多款模型**

README 声称由麻省理工学院 AI 研究所提供免费的 OpenAI 兼容 API，聚合 13 个模型（Claude、GPT、GLM 系列），通过 PowerShell 一键脚本或 opencode.json 配置接入，首次请求需回复 Yes 接受使用协议，会话有效 24 小时。提供 /v1/chat/completions、/v1/responses、/v1/models 端点，支持流式输出。注意：README 中的模型名称与声称的合作方无法在仓库内验证，选型时需自行核实提供方身份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 兼容端点（chat/completions、responses、models），支持流式输出
- 声称聚合 13 个模型，README 列出完整模型目录与免费定价
- PowerShell 一键脚本接入，或下载 opencode.json 配置文件
- 首次请求回复 Yes 后 24 小时免重复验证

## 适用场景

- 为已使用 OpenAI 兼容工具的项目接入该端点
- 在 OpenCode 或 Codex CLI 中配置该 API 使用其模型目录

## 场景标签

`模型网关` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L67: - **Open protocol.** Standard OpenAI-compatible endpoints — works with the tools you already use.
> L115: |`POST`|`/v1/chat/completions`|OpenAI Chat Completions — for OpenCode and agents. Streaming supported|

## 星数曲线

```mermaid
xychart-beta
    title "rinbayconra1977/mit-institute-free-ai-api 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 116 --> 946
    line [185, 877]
```

2026-12-05 185 → 2026-12-06 877（+692）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `29b3c605e00d` · [字段定义](../../DATASET.md)*
