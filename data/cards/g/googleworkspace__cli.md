# googleworkspace/cli

⭐ 32,923 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/googleworkspace/cli) · [官网](https://developers.google.com/workspace/guides/workspace-cli)

**给人类与 AI 代理统一访问 Google Workspace API 的 CLI**

社区维护的 Google Workspace 命令行工具，覆盖 Drive、Gmail、Calendar 等全部 Workspace API。命令面在运行时读取 Google Discovery Service 动态生成，新端点自动纳入；输出结构化 JSON，支持自动分页与 dry-run。附带 100+ Agent Skills 与 50 个工作流配方，可作为 Gemini CLI 扩展安装；提供交互式 OAuth、无头 CI 导出、Service Account 与访问令牌多种认证流程。官方指出 Google 现已提供官方版 gwscli，本工具为社区项目、处于活跃开发期、v1.0 前可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 动量与使用信号

- 维护:`active` — 距上次 push 11.5 天,年发版 44,43 位贡献者
- 涨星:近 1 天 **+64**(自 20261016 起算)
- 安装:npm 包 `@googleworkspace/cli` 月下载 215,882
- 平台:MACOS / LINUX · 协议:—

## 能力要点

- 运行时读取 Discovery Service 动态构建全部命令面
- 附带 100+ Agent Skills 与 50 个 Gmail/Drive/Docs/Calendar/Sheets 配方
- 支持 Gemini CLI 扩展与 OpenClaw skills 接入
- 多认证流程：交互式 OAuth、CI 导出、Service Account、访问令牌

## 适用场景

- 让 AI 代理直接管理我的 Drive、Gmail、Calendar
- 在 CI/无头环境用凭据导出运行 Workspace 操作
- 用 +agenda、+standup-report 等辅助命令处理日常工作流

## 场景标签

 · 领域:开发者工具/API 客户端

## 证据(README 行号)

> L3: **One CLI for all of Google Workspace — built for humans and AI agents.**
> L74: **For AI agents** — every response is structured JSON. Pair it with the included agent skills and your LLM can mana

## 星数曲线

```mermaid
xychart-beta
    title "googleworkspace/cli 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 32412 --> 32941
    line [32456, 32488, 32532, 32548, 32553, 32572, 32586, 32601, 32623, 32637, 32643, 32646, 32664, 32705, 32726, 32738, 32744, 32758, 32783, 32791, 32809, 32821, 32830, 32846, 32857, 32874, 32897]
```

2026-11-25 32,456 → 2026-12-24 32,897（+441）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a3ef827857e2` · [字段定义](../../DATASET.md)*
