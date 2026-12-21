# volcengine/ark-cli

⭐ 162 · JavaScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/volcengine/ark-cli) · [官网](https://console.volcengine.com/ark/region:cn-beijing/arkcli) · 组织维护 · 中文 README

**把火山方舟能力接入终端与本地 AI Agent 的 CLI**

火山引擎官方 CLI，将火山方舟 MaaS 平台能力暴露为命令行工具与 Agent Skills，供 Claude Code、OpenCode、Codex 等本地 Agent 通过自然语言调用。覆盖模型查询与对话调用、Seedream 生图与 Seedance 生视频、OCR/视频总结/语音转写等多模态理解、Plan 套餐购买管理、精调任务、Endpoint 一键部署、用量账单与 doctor 诊断。通过 npm 安装，经 +connect 将 Skills 注入本机 Agent，支持火山 SSO 登录自动配置 API Key。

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

- 通过 Ark Skills 让本地 Agent 调用方舟模型、生成、部署等能力
- 图片/视频生成产物自动下载到本地
- 覆盖精调、部署、用量、账单、诊断的完整链路命令
- 支持无浏览器环境的 --no-browser 登录，适用远程机/CI/Agent 沙箱

## 适用场景

- 在 Claude Code 等本地 Agent 里用一句话完成模型选择、视频总结和用量查询
- 命令行一键把方舟模型部署为 Endpoint
- 通过 CLI 管理方舟 Plan 套餐、精调任务和账单

## 场景标签

`图像生成` `视频生成` `语音识别` `OCR` · 领域:内容生成

## 证据(README 行号)

> L9: 火山方舟模型、生成、多模态理解、Plan、精调、部署、用量、账单和诊断能力，都可以通过 Ark CLI + Skills 交给 Claude Code、OpenCode、Codex 等本地 Agent 调用。
> L28: Ark CLI 不是让你记住更多命令，而是把火山方舟 MaaS 平台能力变成 Agent 可以调用的工具箱。

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/ark-cli 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-20", "2026-12-21"]
    y-axis "stars" 151 --> 163
    line [152, 153, 154, 155, 157, 158, 157, 158, 159, 160, 162, 162]
```

2026-11-22 152 → 2026-12-21 162（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bf68bc327b28` · [字段定义](../../DATASET.md)*
