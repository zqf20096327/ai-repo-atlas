# KuudoAI/amazon-ads-mcp

⭐ 82 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/KuudoAI/amazon-ads-mcp) · [官网](https://www.kuudo.com/features/amazon-ads-mcp/) · 组织维护

**把 Claude/ChatGPT/Cursor 接到 Amazon Ads API 的 MCP 服务器**

Kuudo 开源的 Amazon Ads MCP 服务器，通过 Model Context Protocol 将 AI 客户端接入 Amazon Ads API，覆盖 Sponsored Products/Brands/Display/TV、DSP、Amazon Marketing Cloud 等服务，开源目录列出 711 个操作、53 个服务。支持自托管（Docker 或 Python 3.10+）与 Kuudo 托管两种部署方式；错误处理采用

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

- 覆盖 Amazon Ads API 的 53 个服务、711 个操作（含 DSP 与 AMC）
- 支持 NA/EU/FE 多区域端点自动路由
- 错误信息内嵌纠正提示的验证器设计
- MIT 许可，可 Docker 或源码自托管

## 适用场景

- 通过 Claude 桌面端创建、更新或分析广告活动
- 代理机构跨多个客户 Amazon Ads 账户统一管理
- 在自有 AWS/GCP 账户中自托管广告工具层
- 运行 Amazon Marketing Cloud 查询与自定义报告

## 场景标签

 · 领域:广告技术/AI 客户端接入

## 证据(README 行号)

> L3: Kuudo’s open-source Amazon Ads MCP server connects Claude, ChatGPT and Cursor to the Amazon Ads API. Check a keyword
> L43: This repository is the **tool layer** of a broader Amazon agent platform. Kuudo gives Amazon agents tools, knowledg

## 星数曲线

```mermaid
xychart-beta
    title "KuudoAI/amazon-ads-mcp 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 74 --> 83
    line [75, 76, 77, 78, 79, 81, 82, 82]
```

2026-11-25 75 → 2026-12-24 82（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `28076f535aad` · [字段定义](../../DATASET.md)*
