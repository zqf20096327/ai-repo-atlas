# binbin7418-dotcom/page2md-mcp

⭐ 3 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/binbin7418-dotcom/page2md-mcp) · 个人维护

**将文档网页转为干净 Markdown 的 MCP 服务器，面向 RAG 流程**

提供 URL 转 Markdown 转换的 MCP 服务器：保留标题、链接、图片、代码块与表格，剥离导航/页脚等非内容元素，并将标签页与折叠面板全部展开转换而非只取可见面板。每次输出附带完整性报告（面板数、截断标记），避免内容缺失无提示。纯 Python 标准库实现，无第三方依赖；可本地 stdio 运行、Docker 运行，或经环境变量接入托管 API，失败时回退本地转换。限制：不执行 JavaScript，合并单元格表格被扁平化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标签页/折叠面板全量转换，附完整性报告防静默丢失
- 纯 Python 标准库，无 pip 依赖，含 Dockerfile
- 免费远程 MCP 端点无需密钥（10 次/分钟/IP 限流）
- 可脱离 MCP 直接以 Python 库调用 converter

## 适用场景

- 为 RAG 管道抓取文档页并确认内容完整
- 让读文档的 agent 获取未被隐藏面板截断的页面
- 批量把文档站内容归档为 Markdown

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L29: This repo is a **Model Context Protocol (MCP) server**: `mcp_server.py`
> L31: the Python standard library — no MCP SDK required. It exposes one tool,
> L5: footer chrome stripped. Built for RAG pipelines and LLM workflows, and

## 星数曲线

```mermaid
xychart-beta
    title "binbin7418-dotcom/page2md-mcp 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `29e59a29e88b` · [字段定义](../../DATASET.md)*
