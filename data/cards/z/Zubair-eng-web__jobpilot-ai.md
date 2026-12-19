# Zubair-eng-web/jobpilot-ai

⭐ 8 · Python · 推送 2026-11-21 · [GitHub](https://github.com/Zubair-eng-web/jobpilot-ai) · 个人维护

**求职者的 AI 职业助手：分析简历、匹配职位并协助投递**

基于 MCP server（43 个工具）与 Gemini 构建的聊天式职业助手，前端提供 Next.js Web UI 与 Streamlit 聊天机器人（后备）。功能覆盖简历分析（技能/教育/经历/缺失技能）、职位发现与评分（Indeed/Remotive/Lever/Greenhouse 及平台告警邮件）、生成定制简历与求职信 PDF、申请追踪与后续邮件草拟、GitHub 仓库浏览分析。内置安全机制：默认关闭自动投递、真实提交前需 dry run 与确认、CAPTCHA/OTP 触发即停。多项真实数据场景尚未验证，部署被作者搁置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- MCP server 提供 43 个工具，Gemini 模型编排调用
- 职位发现覆盖 Indeed、Remotive、Lever、Greenhouse 与平台告警邮件
- human-in-the-loop：CAPTCHA/OTP/登录时停止并邮件通知用户
- API key 面板：在线粘贴、测试、加密存入数据库

## 适用场景

- 上传简历后获得缺失技能分析与职位匹配评分
- 生成基于真实简历事实的定制简历与求职信 PDF
- 追踪投递状态并按计划发送后续跟进邮件
- 浏览并分析 GitHub 热门与 AI 相关仓库

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: JobPilot AI is a chatbot-based career assistant built with an MCP server (43 tools) and Gemini. It analyzes a resume
> L48: 2. The agent (Gemini) picks MCP tools from app/mcp_server.py.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3210600a3373` · [字段定义](../../DATASET.md)*
