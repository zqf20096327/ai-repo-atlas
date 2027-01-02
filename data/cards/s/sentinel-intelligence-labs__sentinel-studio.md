# sentinel-intelligence-labs/sentinel-studio

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sentinel-intelligence-labs/sentinel-studio) · [官网](https://sentinel-intelligence.ai/en/studio/) · 组织维护 · 中文 README

**本地可视化构建 AI agent 并发布聊天页的桌面工具**

一个在本地电脑上运行的 AI agent 可视化构建工具：通过拖画工作流、选择模板（如 Data analyst）或用自然语言描述任务生成步骤；内置测试用例与审批机制，发布前验证 agent 行为，可发布为聊天页面（本机或自有服务器）。支持本地显卡模型或以自备 key 接入云端模型，agent 可搜索网页、运行代码、操作浏览器并生成 Excel/图表/报告，可连接文档、数据库、MCP 服务器及多个 SaaS 服务，支持定时或文件/邮件触发，支持多渠道聊天与 API。提供 Windows/macOS/Linux 安装包、源码运行与 Docker 方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可视化工作流构建 + 测试用例与审批机制后发布
- 支持本地模型（显卡运行）或自备 key 的云端模型
- agent 可搜索网页、运行代码、操作浏览器、生成 Excel/报告
- 多渠道部署：聊天页、Telegram/Slack/WhatsApp/Teams、API

## 适用场景

- 在本机搭建并测试 AI agent 后发布给他人使用
- 用模板快速配置数据分析类 agent 流程
- 设置审批点控制 agent 可自动执行的操作
- 定时或邮件/文件触发自动化工作流

## 场景标签

`数据分析` `工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Build an AI agent, prove it works, then let other people use it. All on your own computer.**
> L40: 1. Choose **Templates → Data analyst** and press **Send**. Studio offers to set up a local model, or to add a key f
> L49: - **Use any model:** local ones on your graphics card, or a cloud model with your own key.

## 星数曲线

```mermaid
xychart-beta
    title "sentinel-intelligence-labs/sentinel-studio 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fc81b3025ea2` · [字段定义](../../DATASET.md)*
