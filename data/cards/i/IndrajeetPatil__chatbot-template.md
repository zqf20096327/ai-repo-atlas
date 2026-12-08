# IndrajeetPatil/chatbot-template

⭐ 10 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/IndrajeetPatil/chatbot-template) · [官网](https://www.indrapatil.com/chatbot-template/) · 个人维护

**面向开发者的 LLM 聊天机器人全栈项目模板**

提供 React 前端加 FastAPI 后端的全栈聊天机器人项目模板：浏览器请求经 Vite/nginx 代理到 /api/v1/chat，后端做校验与限流，使用服务端保存的凭据调用 Azure OpenAI 部署，并以流式 Markdown（含代码高亮与 LaTeX）返回。界面支持明暗主题、模型与推理选项切换、停止/重新生成/复制。通过 make setup/make service 本地运行，文档覆盖配置、Docker、安全与 CI 质量检查。GitHub Pages 上的演示仅为前端，不含后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- React + FastAPI 全栈模板，凭据保留在服务端
- 流式回复渲染 Markdown、代码高亮与 LaTeX
- make setup/make service 一键本地运行，支持前后端分开启动
- 带 make qa 质量检查、pre-commit 钩子与 GitHub Actions 检查

## 适用场景

- 以模板起步搭建自己的 LLM 聊天机器人
- 接入自有 Azure OpenAI 部署并配置凭据
- 参考其架构与质量检查组织全栈项目

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L6: A minimal full-stack chatbot with a React frontend and FastAPI backend,
> L32: > This repository is a template for building your own chatbot; follow the
> L67: See getting started for configuration and Docker,

## 星数曲线

```mermaid
xychart-beta
    title "IndrajeetPatil/chatbot-template 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6d40697c7c6b` · [字段定义](../../DATASET.md)*
