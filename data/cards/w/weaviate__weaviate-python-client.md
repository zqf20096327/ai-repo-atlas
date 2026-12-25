# weaviate/weaviate-python-client

⭐ 233 · Python · BSD-3-Clause · 推送 2026-12-24 · [GitHub](https://github.com/weaviate/weaviate-python-client) · [官网](https://docs.weaviate.io/weaviate/client-libraries/python) · 组织维护

**Weaviate 向量数据库的官方 Python 客户端**

连接 Weaviate 向量数据库的官方 Python 客户端：提供同步与异步两套 API，通过 REST 与 gRPC 通信，支持集合管理及向量、关键词、混合搜索。主包 weaviate-client 面向 CPython 应用与数据写入；另提供 weaviate-client-web 在 Pyodide（浏览器 WebAssembly）环境运行异步客户端，经由 gRPC-Web 访问。支持连接本地实例、Weaviate Cloud，并可在 Linux/macOS 从 Python 进程内嵌启动 Weaviate 二进制；需 Python 3.11+，浏览器端存在密钥暴露与 CORS、服务端批处理不可用等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同步与异步客户端，经 REST 和 gRPC 与服务器通信
- Pyodide 浏览器构建（weaviate-client-web，gRPC-Web 通道）
- 支持向量、关键词与混合搜索及集合管理
- Embedded Weaviate：从 Python 进程内嵌启动 Weaviate（Linux/macOS）

## 适用场景

- 为应用脚本接入 Weaviate 向量数据库并管理集合
- 在浏览器页面、marimo 笔记本或 Web Worker 中查询 Weaviate
- 编写向量化数据并执行向量/混合检索的数据写入脚本

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: The official Python client for Weaviate, the open-source vector database.
> L14: |`weaviate-client`|Apps, scripts and data ingestion. Has a sync client and an async client. Talks to Weaviate over 
> L15: |`weaviate-client-web`|Running the async client in a browser page, a marimo notebook or a Web Worker. Talks to Weav

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/weaviate-python-client 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-06", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 229 --> 234
    line [230, 231, 232, 233, 233]
```

2026-11-26 230 → 2026-12-25 233（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `83205bee3f29` · [字段定义](../../DATASET.md)*
