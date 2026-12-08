# brianirish/laravel-mcp-companion

⭐ 38 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/brianirish/laravel-mcp-companion) · [官网](https://pypi.org/project/laravel-mcp-companion/) · 个人维护

**本地离线托管 Laravel 全版本文档的 MCP server，供 AI 助手检索阅读**

以 MCP server 形式运行的文档检索工具：将 Laravel 6.x 至 13.x 框架文档、Forge/Vapor 等官方服务、Livewire/Filament 等包文档以及学习资料打包到本地，提供 12 个工具供 AI 助手做排序搜索、分节阅读、版本对比与文档更新，全部工具返回符合声明 schema 的 JSON。文档随 Docker 镜像或 Python 包分发，工作时不联网即可回答；默认仅向客户端暴露 4 个工具以减少上下文占用，项目每晚重新抓取并发布文档。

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

- 本地持有 Laravel 6.x–13.x 全版本文档、官方服务与常用包文档，离线可用
- 12 个 MCP 工具：排序搜索、分节/整页阅读、版本对比、文档更新、包目录查询
- 工具返回符合声明 schema 的 JSON，工具清单由契约文件与测试约束
- 默认仅暴露 4 个工具以节省模型上下文，支持列出全部 12 个

## 适用场景

- 让 AI 助手在离线或隔离网络环境下查询 Laravel 文档
- 在旧版本 Laravel 项目中查询对应版本文档或对比升级差异
- 在不打开代码的聊天客户端里直接查 Laravel 资料

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: Laravel MCP Companion is an MCP server that keeps Laravel's
> L14: documentation on your machine and lets an AI assistant search and read it. It holds the framework

## 星数曲线

```mermaid
xychart-beta
    title "brianirish/laravel-mcp-companion 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-23", "2026-12-05", "2026-12-08"]
    y-axis "stars" 37 --> 40
    line [38, 39, 38, 38]
```

2026-11-08 38 → 2026-12-08 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `25ab6ba46741` · [字段定义](../../DATASET.md)*
