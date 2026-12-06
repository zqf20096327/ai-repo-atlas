# volcengine/ark-cli

⭐ 158 · jq · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/volcengine/ark-cli) · [官网](https://console.volcengine.com/ark/region:cn-beijing/arkcli) · 组织维护 · 中文 README

**把火山方舟能力装进终端与本地 AI Agent 的 CLI**

火山引擎官方的命令行工具，将火山方舟 MaaS 平台能力封装为 CLI 命令与 Agent Skills：覆盖模型调用、Seedream 生图、Seedance 生视频、OCR/视频总结/语音转写等多模态理解、Plan 套餐管理、精调训练、Endpoint 一键部署、用量账单与诊断。通过 `arkcli +connect` 将 Skills 注入 Claude Code、OpenCode、Codex 等本地 Agent，由 Agent 选择命令并组合调用。经 shell 脚本或 npm 全局安装，支持 SSO 登录与无浏览器环境认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成媒体、多模态理解、部署 Endpoint 均可单命令完成
- 内置 Agent Skills，可注入 Claude Code 等本地 Agent
- 覆盖精调、部署、用量、账单、doctor 诊断全链路
- 支持 SSO 登录与 --no-browser 无头环境认证

## 适用场景

- 让本地 Agent 用自然语言调用方舟的生图生视频能力
- 命令行完成模型选型、Plan 开通到 Endpoint 部署
- 在远程开发机或 CI 沙箱中管理方舟资源与用量

## 场景标签

`图像生成` `视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L9: 火山方舟模型、生成、多模态理解、Plan、精调、部署、用量、账单和诊断能力，都可以通过 Ark CLI + Skills 交给 Claude Code、OpenCode、Codex 等本地 Agent 调用。
> L28: Ark CLI 不是让你记住更多命令，而是把火山方舟 MaaS 平台能力变成 Agent 可以调用的工具箱。
> L21: - **Agent 接入**：安装 Ark Skills，配置 Harness / MCP，让本地 Agent 调用方舟能力

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/ark-cli 星数(近 10 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 147 --> 159
    line [148, 149, 151, 152, 153, 154, 155, 157, 158, 158]
```

2026-11-06 148 → 2026-12-06 158（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `429fbb381a35` · [字段定义](../../DATASET.md)*
