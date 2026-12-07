# 0xMassi/webclaw

⭐ 2,474 · Rust · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/0xMassi/webclaw) · [官网](https://webclaw.io) · 个人维护

**面向 LLM 与 agent 的本地网页内容提取工具（CLI/MCP/REST）**

Rust 编写的网页抓取与结构化提取工具，将 URL 转为干净的 markdown、JSON 或 LLM 就绪文本。提供 CLI、REST API、MCP server 与 Python 绑定，可通过 npx 安装器接入 Claude Code、Cursor 等 MCP 客户端，也可自托管服务器。功能覆盖单页抓取、主内容过滤、CSS/XPath 选择器、表格转 JSON、按文本查找元素、按问题保留相关段落、RAG 分块与编号引用。Windows 源码构建需 Rust、CMake、LLVM、NASM 等工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI、MCP server、REST API 与 Python 包多种接入方式
- CSS/XPath 选择器与 --field 输出结构化 JSON 记录
- --chunk 按 token 估算生成 RAG 检索分块，支持 overlap 与爬取
- --query 按问题对段落打分，仅保留相关内容

## 适用场景

- 为 RAG 管道把网页转成分块文本入库
- 让 agent 通过 MCP 读取并提取页面结构化数据
- 抓取页面数据表格导出为 JSON
- 在长文档中按问题只保留相关段落供 agent 阅读

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L10:  CLI, MCP server, REST API, and SDKs for AI agents and RAG pipelines.
> L31: webclaw.io is the hosted web extraction API for webclaw. This repo contains the open-source CLI, MCP server, extrac

## 星数曲线

```mermaid
xychart-beta
    title "0xMassi/webclaw 星数(近 22 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2380 --> 2482
    line [2388, 2436, 2439, 2440, 2442, 2443, 2446, 2450, 2452, 2441, 2440, 2442, 2443, 2448, 2452, 2457, 2458, 2462, 2466, 2471, 2473, 2474]
```

2026-11-07 2,388 → 2026-12-07 2,474（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `48470f3c1792` · [字段定义](../../DATASET.md)*
