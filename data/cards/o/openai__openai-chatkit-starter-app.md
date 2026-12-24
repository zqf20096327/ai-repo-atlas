# openai/openai-chatkit-starter-app

⭐ 903 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/openai/openai-chatkit-starter-app) · [官网](https://platform.openai.com/docs/guides/chatkit) · 组织维护

**开发者用 OpenAI ChatKit 构建聊天前端与 Python agent 的启动模板**

React 前端 + FastAPI 后端的自托管启动应用：FastAPI 通过 Agents SDK 流式转发 OpenAI Responses API 的回复，agent、模型与存储可独立于 UI 更换。前置条件为 Node.js 26 LTS、npm 与 uv（自动获取 Python 3.11+）；需在 .env.local 配置 OPENAI_API_KEY 且密钥保留在服务端。默认临时存储按浏览器会话保存，重启即清空；对外提供服务前 README 要求自行添加认证、访问控制与持久化存储。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- React 前端 + FastAPI 后端，经 Agents SDK 流式调用 OpenAI Responses API
- agent、模型、存储均可独立于 UI 更换，支持 CHATKIT_MODEL 切换模型
- 提供欢迎界面、可编辑提示词、文件上传/下载/引用等指引
- 自托管部署路径与部署排障文档

## 适用场景

- 快速搭建基于 OpenAI 模型的自托管聊天应用原型
- 替换 agent 与模型，定制自己的对话服务
- 从托管版 ChatKit 迁移到自托管部署

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Run ChatKit with a React frontend and a Python agent on your own server. FastAPI streams replies from the OpenAI Res
> L9: Install Node.js 26 LTS with npm and uv. uv manages the Python environment and downloads a compatible Python interpre

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-chatkit-starter-app 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 897 --> 903
    line [898, 899, 900, 899, 900, 901, 902, 902]
```

2026-11-25 898 → 2026-12-24 902（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0d1252ec7845` · [字段定义](../../DATASET.md)*
