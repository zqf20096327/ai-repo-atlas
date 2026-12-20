# brianirish/laravel-mcp-companion

⭐ 38 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/brianirish/laravel-mcp-companion) · [官网](https://pypi.org/project/laravel-mcp-companion/) · 个人维护

**MCP 服务器：让 AI 助手离线检索全版本 Laravel 文档**

把 Laravel 6.x–13.x 各版本框架文档、官方服务（Forge/Vapor 等）与常用包文档打包在本机，通过 MCP 协议向 AI 助手提供 12 个检索与阅读工具，含排序搜索、版本对比、包目录与学习路径。文档随 Docker 镜像或 Python 包分发，运行期不联网取文档，仅在请求更新或启动时校验版本列表时访问 GitHub。夜间重新抓取文档并发布。处于 pre-1.0 阶段，除两个实验性工具外承诺工具接口稳定。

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

- 覆盖 Laravel 6.x–13.x 各版本文档及官方服务与包文档
- 文档随包/镜像本地分发，可离线与空气隔离环境运行
- 12 个 MCP 工具返回符合 schema 的 JSON，接口有契约测试保障
- 默认仅暴露 4 个工具以节省模型上下文，可切换列出全部 12 个

## 适用场景

- 在聊天客户端中不打开项目代码时查询任意 Laravel 版本文档
- 对比两个 Laravel 版本页面差异以评估升级
- 为特定需求查找推荐的 Laravel 包

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L13: Laravel MCP Companion is an MCP server that keeps Laravel's
> L14: documentation on your machine and lets an AI assistant search and read it. It holds the framework
> L26: - **Fully local.** The documentation ships inside the Docker image and the Python package. Your

## 星数曲线

```mermaid
xychart-beta
    title "brianirish/laravel-mcp-companion 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-12-05", "2026-12-20"]
    y-axis "stars" 37 --> 40
    line [38, 39, 38, 38]
```

2026-11-21 38 → 2026-12-20 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `75fd65697848` · [字段定义](../../DATASET.md)*
