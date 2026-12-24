# Youhai020616/xiaohongshu

⭐ 33 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Youhai020616/xiaohongshu) · [官网](https://freepost.io/zh/channels/xiaohongshu) · 个人维护 · 中文 README

**面向 AI Agent 的小红书命令行工具：搜索/发布/互动/数据**

以 Python CLI 封装小红书网页端能力，采用 MCP 服务 + CDP 浏览器自动化双引擎，MCP 不可用时自动回退 CDP。提供搜索筛选、图文视频发布、点赞收藏评论回复、创作者数据看板导出、通知与主页查询；几乎所有命令支持 --json-output（stdout 只输出统一 JSON 信封、进度走 stderr），并可通过 FastAPI 以 REST API 暴露全部能力，支持 Docker 一键部署与多账号隔离。README 声明处于 Alpha 阶段，仅供学习研究，存在账号风控风险。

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

- MCP 服务 + CDP 自动回退的双引擎架构
- 统一 JSON 信封输出（--json-output），Agent 可解析、可管道给 jq
- REST API 以 HTTP 暴露全部命令能力（FastAPI + Swagger）
- docker compose 一条命令启动 MCP + Chrome + CLI

## 适用场景

- 让 Claude Code / OpenClaw 等Agent 代为搜索选题并发布小红书内容
- 批量导出搜索结果与创作者数据为 CSV
- 多账号隔离管理小红书登录态与互动操作

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L2:  小红书命令行工具 — 搜索、发布、互动、数据分析，对 AI Agent 友好。
> L71: - 🏗️ **双引擎** — MCP 服务（快）+ CDP 自动回退
> L72: - 🤖 **Agent 友好** — `--json-output` 成功与失败都输出统一信封；stdout 只有数据，进度走 stderr

## 星数曲线

```mermaid
xychart-beta
    title "Youhai020616/xiaohongshu 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-25 32 → 2026-12-24 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c67c51182f53` · [字段定义](../../DATASET.md)*
