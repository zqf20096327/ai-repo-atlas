# mochyai/mochy

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/mochyai/mochy) · [官网](https://app.mochyai.com) · 组织维护 · 中文 README

**纯 Go 云原生 Agent Harness：会话云端托管、多设备接力**

Mochy 是一个开源、可自托管的云原生 Agent Harness，核心由纯 Go 编译为单个二进制文件。会话与执行托管于服务端，支持桌面端发起任务后在手机 PWA 上接力跟进、审批与插话；Agent 可在云端容器沙箱运行，也可经轻量客户端接入个人电脑读写本地文件与执行命令。内建多 API Key 加密托管、故障自动切线，原生直连 Anthropic Messages、OpenAI Responses、Google Gemini 协议。提供桌面版、Docker 单机版与多实例云端版三种形态，支持 PostgreSQL、S3、OIDC、Prometheus 可观测性与水平扩展。基准与内存对比数据由项目自测给出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 Go 单二进制，无需外部语言运行时，桌面/单机/云端三形态同一内核
- 多 API Key 集中加密托管，限流或断流时自动静默切线并保全半截进度
- 原生协议直连 Anthropic Messages / OpenAI Responses / Google Gemini
- 会话树存储于关系型数据库，任意节点分叉且多分支并行推进

## 适用场景

- 在个人服务器或 NAS 上自托管，手机随时跟进电脑上发起的 Agent 任务
- 团队云端部署，多用户隔离并接入 OIDC 统一登录
- 把散落各处的 API Key 集中托管并按优先级编排调度

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L12: Mochy 是一个开源、可自托管的云原生 Agent Harness。
> L14: 你可以选择像常规单机 Harness 一样在本地开箱即用；也可以将它部署上云，享受 Agent 7×24 小时持续在线、轻松触及你的每一台设备——哪怕随时合上笔记本出门，掏出手机依然无缝接力控场。
> L47: - **各家皆原生，拒绝低人一等。** Mochy 拒绝用兼容格式或是内部转换阉割模型。无论是 Anthropic Messages、OpenAI Responses 还是 Google Gemini，全部以各自最新一代的原生协议

## 星数曲线

```mermaid
xychart-beta
    title "mochyai/mochy 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 14
    line [3, 11, 13, 13]
```

2026-12-25 3 → 2026-12-31 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `64ca51b25121` · [字段定义](../../DATASET.md)*
