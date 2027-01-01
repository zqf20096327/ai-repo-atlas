# hungga1711/ez-ai-agent

⭐ 32 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/hungga1711/ez-ai-agent) · 个人维护

**开发者用系统提示词快速生成 LLM 包装 API 的平台**

面向开发者的开源平台：输入 system prompt、API 路径和请求/响应数据结构，即可生成包装既有 LLM provider API 的自定义端点。技术栈为 React+Vite 前端、Node.js 后端、PostgreSQL 数据库，提供三种部署方式（根目录 docker-compose、分服务 docker-compose、yarn 手动安装），生成后的 API 可通过内置执行功能或 Postman 测试。README 注明响应 Schema 构建器存在 UI 卡顿的已知问题，项目代码由 AI 全量生成。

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

- 通过 system prompt + 请求/响应结构配置生成自定义 LLM API 端点
- 支持包装 OpenAI、Google Gemini、DeepSeek 等 provider API
- 提供根目录与分服务的 docker-compose 部署方式
- 内置 Execute 功能测试生成的 API

## 适用场景

- 把通用 LLM 能力封装成面向特定业务的 API 端点
- 快速给应用接入大语言模型能力
- 用 Postman 等工具测试自建的 AI 接口

## 场景标签

`提示工程` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: EZ AI Agent is an innovative open-source platform that enables developers to quickly create LLM AI wrappers. By simp
> L9: The core functionality of EZ AI Agent is to create new custom APIs that wrap around existing LLM provider APIs (like

## 星数曲线

```mermaid
xychart-beta
    title "hungga1711/ez-ai-agent 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-01"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-03 31 → 2027-01-01 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `ccc6eb0cb71c` · [字段定义](../../DATASET.md)*
