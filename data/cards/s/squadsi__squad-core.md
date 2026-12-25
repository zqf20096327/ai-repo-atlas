# squadsi/squad-core

⭐ 5 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/squadsi/squad-core) · [官网](https://squadcode.ai) · 组织维护 · 中文 README

**自托管 AI 软件团队：自然语言请求生成已验证 PR**

自托管的多阶段代码生成流水线：用户用自然语言描述改动，系统基于代码库索引（Atlas：符号、路由、表、跨仓链接）制定计划，经人工批准后在分支上执行，于沙箱构建器中通过构建+测试门禁后才提交标注 VERIFIED 的草稿 PR。通过 Docker Compose 部署，代码、Postgres 与密钥均留在本机，端口绑定 127.0.0.1。每个阶段可指定不同模型，提供 cheapest、best-quality、all-chinese、fully-local 预设。处于 pre-1.0 预览状态，API 与配置可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- plan → 人工批准 → 分支执行 → 沙箱构建测试门禁 → 草稿 PR 的流程
- 每阶段一模型：OpenAI、Anthropic、DeepSeek、GLM、Kimi、xAI、OpenRouter 或本地 OpenAI 兼容服务器
- Atlas 代码库索引与分阶段 token/成本统计，可选跨模型基准测试
- 沙箱构建器：降权 uid、环境变量白名单、默认不挂载 Docker socket

## 适用场景

- 本机自托管让 AI 按自然语言请求产出待审 PR
- 多阶段为不同任务指定不同模型并统计成本
- 无隐藏降级要求的团队：缺模型/密钥直接报错而非静默替换

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: **Describe a change in plain language.** squad-core plans it against your real codebase, waits for
> L12: your approval, writes the code on a branch, builds and tests it in a sandbox, and opens a pull
> L24: - 🔑 **Any model, your key** — OpenAI, Anthropic, DeepSeek, GLM, Kimi, xAI, OpenRouter, or a local OpenAI-compatible

## 星数曲线

```mermaid
xychart-beta
    title "squadsi/squad-core 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5]
```

2026-12-23 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `16eaaa722514` · [字段定义](../../DATASET.md)*
