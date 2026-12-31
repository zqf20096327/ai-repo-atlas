# cohere-ai/cohere-compass-sdk

⭐ 13 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cohere-ai/cohere-compass-sdk) · 组织维护

**操作 Compass 索引与文档解析服务的 Python SDK**

Compass SDK 是一个 Python 库，通过 CompassParserClient 调用 Compass Parser API（RESTful）解析 pdf/docx/json/csv 等多格式文件，支持本地、S3、GCS 等文件系统，需托管 Compass 服务器；CompassClient 用于对 Compass 索引执行文档创建、删除与搜索。提供 uploads 扩展批量上传目录并支持断点续传（SQLite/文件/内存三种 job store）、prune 与 dry_run；v2.0 引入异步客户端与异常式错误处理。通过 pip/poetry/uv 安装，开发者用 Poetry 管理环境、pytest 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CompassParserClient 支持单/多文件与整目录解析，覆盖 pdf、docx、json、csv 等格式及本地/S3/GCS 文件系统
- uploads 扩展支持断点续传（SQLite/JSON 文件/内存三种 job store）、prune 同步删除与 dry_run 预演
- v2.0 支持异步客户端（CompassAsyncClient），错误处理改为异常抛出
- pip/poetry/uv 三种安装途径，可选 extras 安装扩展依赖

## 适用场景

- 将本地或云存储中的文档批量解析并插入 Compass 索引
- 在 Python 应用中以编程方式创建、删除、搜索 Compass 索引文档
- 大目录上传需要可中断恢复与按 include/exclude 模式同步的场景

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: The Compass SDK is a Python library that allows you to parse documents and insert them
> L8: In order to parse documents, the Compass SDK relies on the Compass Parser API, which is
> L18: To insert parsed documents into a `Compass` index, the Compass SDK provides a

## 星数曲线

```mermaid
xychart-beta
    title "cohere-ai/cohere-compass-sdk 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [14, 13, 13]
```

2026-12-01 14 → 2026-12-31 13（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `26e42d695285` · [字段定义](../../DATASET.md)*
