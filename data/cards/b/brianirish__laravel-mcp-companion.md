# brianirish/laravel-mcp-companion

⭐ 38 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/brianirish/laravel-mcp-companion) · [官网](https://pypi.org/project/laravel-mcp-companion/) · 个人维护

**为 AI 助手本地提供全版本 Laravel 文档的 MCP 服务器**

以 MCP 服务器形式运行的文档服务：把 Laravel 6.x–13.x 框架文档、官方服务（Forge/Vapor/Nova 等）与 Livewire、Filament 等包文档打包进 Docker 镜像或 Python 包，本地离线可查，提供 12 个工具做排名搜索、章节阅读、版本对比与文档更新，输出符合声明的 JSON schema。每晚重新抓取文档发布新版镜像；默认只向客户端暴露 4 个工具以节省上下文。适用于无项目打开的纯聊天客户端场景。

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

- Laravel 6.x–13.x 全版本文档与官方服务、常用包文档本地离线持有
- 12 个 MCP 工具：排名搜索、章节阅读、版本对比、包目录推荐
- 输出匹配声明 schema 的 JSON 对象，工具接口由契约文件与测试约束
- 默认仅暴露 4 个工具，工具描述不占模型上下文

## 适用场景

- 在 Cursor/Claude 中离线查询任意版本 Laravel 文档
- 升级前对比两个 Laravel 版本的页面差异
- 为描述的需求查找并推荐 Laravel 包

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L13: Laravel MCP Companion is an MCP server that keeps Laravel's
> L110: Twelve tools. API.md documents every argument and result field.

## 星数曲线

```mermaid
xychart-beta
    title "brianirish/laravel-mcp-companion 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 37 --> 40
    line [39, 38, 38]
```

2026-11-24 39 → 2026-12-23 38（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `66334bc18a83` · [字段定义](../../DATASET.md)*
