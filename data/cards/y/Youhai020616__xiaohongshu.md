# Youhai020616/xiaohongshu

⭐ 33 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/Youhai020616/xiaohongshu) · [官网](https://freepost.io/zh/channels/xiaohongshu) · 个人维护 · 中文 README

**面向 AI Agent 的小红书命令行工具：搜索、发布、互动、数据导出**

以 CLI 形式封装小红书网页端操作的 Python 工具，采用 MCP 服务（Go 二进制，上游自动下载）+ CDP 浏览器脚本双引擎，引擎可自动切换或强制指定。功能覆盖关键词搜索与筛选、图文/视频发布（定时、可见范围、标签）、点赞收藏评论回复、创作者数据看板导出、通知读取、多账号 Chrome Profile 隔离。面向 Agent 提供 --json-output 统一信封输出（stdout 仅数据、进度走 stderr、固定错误码），并可经 FastAPI 以 REST API 暴露全部能力。README 标注当前处于 Alpha 阶段，仅供学习研究，存在账号风控风险。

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

- MCP + CDP 双引擎，自动选择或手动强制
- 几乎所有命令支持 --json-output 统一 JSON 信封，固定错误码
- 短索引机制：search → read 1 → like 1 无需复制 ID
- REST API（FastAPI）与 Docker 一键部署两种服务化方式

## 适用场景

- 让 Claude Code 等 Agent 代为搜索和发布小红书内容
- 批量导出搜索结果与创作者数据为 CSV/JSON
- 多账号隔离管理小红书运营

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L2:  小红书命令行工具 — 搜索、发布、互动、数据分析，对 AI Agent 友好。
> L71: - 🤖 **Agent 友好** — `--json-output` 成功与失败都输出统一信封；stdout 只有数据，进度走 stderr
> L205: |**MCP 服务**|搜索、发布、点赞、收藏、评论、回复、主页、推荐|Go 二进制（上游 xiaohongshu-mcp），HTTP JSON-RPC|

## 星数曲线

```mermaid
xychart-beta
    title "Youhai020616/xiaohongshu 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-19"]
    y-axis "stars" 31 --> 34
    line [32, 33, 33]
```

2026-11-20 32 → 2026-12-19 33（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2836763da4cf` · [字段定义](../../DATASET.md)*
