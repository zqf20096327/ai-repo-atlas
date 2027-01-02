# DevnorsAI/devnors-data-python

⭐ 1,097 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/DevnorsAI/devnors-data-python) · [官网](https://data.devnors.com) · 组织维护 · 中文 README

**给 AI Agent 一个 API Key 调用中国法律/企业/海关等 8 类数据**

Devnors Data 的官方 Python SDK：统一 query() 方法通过单一 HTTPS 网关调用 8 个域、71 种中国数据类型（法律法规与裁判文书、企业工商与风险、关键词流量、论文专利、HS 编码与关税、招投标、高考数据、快递/搜索/嵌入/发票 OCR），按次以人民币计费并返回 cost 与 request_id。错误带 code/retryable/next_action，规格以 capabilities.json 与 llms.txt 机器可读形式提供，可直接作为 LLM function-calling 工具或 MCP server 接入；法律条文命中带指向官方文本的 source_url。依赖 httpx，支持同步与异步客户端。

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

- 8 个域 71 种数据类型，统一 POST /v1/data/query 与 query() 方法
- 为 agent 设计：错误含 code/retryable/next_action，规格机器可读（capabilities.json、llms.txt）
- 可作 MCP server 接入 Cursor/Claude Desktop 等，支持远程 URL 或本地 pip 安装
- 同步与异步客户端，唯一依赖 httpx，paginate() 自动翻页

## 适用场景

- 给 LLM agent 挂一个可查中国法律法规与裁判文书的工具
- 对目标公司做工商与司法风险的尽调脚本
- 按省份分数生成高考冲稳保志愿推荐
- 监控特定地区与金额的中标公告并追踪项目时间线

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L99: - **Built for agents.** Errors carry `code`, `retryable` and `next_action`, and the full spec is machine-readable: 
> L167: **As a function-calling tool.** Any LLM that supports tool or function calling can use `query()` as a single gener

## 星数曲线

```mermaid
xychart-beta
    title "DevnorsAI/devnors-data-python 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1048 --> 1101
    line [1052, 1061, 1066, 1070, 1071, 1074, 1088, 1094, 1097, 1097]
```

2026-12-23 1,052 → 2027-01-02 1,097（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `bd45ee2312a6` · [字段定义](../../DATASET.md)*
