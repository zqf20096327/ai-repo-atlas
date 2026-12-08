# tastyeffectco/sandboxd

⭐ 1,012 · Go · MIT · 推送 2026-12-07 · [GitHub](https://github.com/tastyeffectco/sandboxd) · [官网](https://sandboxd.io/) · 个人维护

**自托管 AI 代理平台：代理在隔离沙箱中定时工作并按需构建应用**

sandboxd 是一个自托管的开源代理基础设施：通过 Home 聊天将任务分派给多个代理（Hermes、OpenClaw、OpenMausBot），代理在各自隔离容器中运行定时任务、浏览网页、通过 Telegram 通知用户；编码代理（OpenCode、Claude Code、Codex、Pi）在私有沙箱中构建应用并生成预览链接。底层为单个 Go 程序驱动 Docker，配合 Traefik 与 SQLite，提供 /v1 HTTP API。自托管版 MIT 免费，另有 sandboxd Cloud 公网域名服务（$9.99/服务器/月）与托管选项。当前为 Beta 0.x，API 认证默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 代理在锁定容器中运行定时任务并经 Telegram 汇报
- 编码代理在沙箱内构建应用，每步可检查点回退
- /v1 HTTP API 支持为自有用户运行多个沙箱
- 接入 OpenAI/Anthropic 兼容端点、本地服务器与 LiteLLM 网关

## 适用场景

- 在自己服务器上运行长期定时代理（如监控价格、按周规划）
- 用一句话让编码代理生成带预览链接的应用
- 为自己的产品搭建每用户隔离的预览环境
- 一键安装开源应用（白板、图表、笔记等）

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L132: sandboxd is also an **engine you can build on**. Everything the console does is a
> L147: - **One Go program driving Docker,** with Traefik for links and SQLite for state:

## 星数曲线

```mermaid
xychart-beta
    title "tastyeffectco/sandboxd 星数(近 22 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 980 --> 1013
    line [982, 986, 988, 989, 991, 994, 996, 997, 998, 999, 1001, 1002, 1003, 1004, 1005, 1006, 1005, 1007, 1011, 1010, 1011, 1011]
```

2026-11-08 982 → 2026-12-08 1,011（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `874de3ba5fcb` · [字段定义](../../DATASET.md)*
