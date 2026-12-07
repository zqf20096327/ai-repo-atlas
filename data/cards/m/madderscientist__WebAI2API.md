# madderscientist/WebAI2API

⭐ 38 · TypeScript · 推送 2026-10-31 · [GitHub](https://github.com/madderscientist/WebAI2API) · 个人维护 · 中文 README

**将 DeepSeek 网页版封装为 OpenAI 兼容 API 的个人自用工具**

以 Node.js 逆向调用 DeepSeek 网页接口（非官方 API Key 通道），提供 completions 与 responses 两种 HTTP 服务，responses 封装复用网页端自带的记忆管理以维持会话；通过提示词工程实现工具调用。提供凭证抓取（浏览器/CDP）、本地服务端、注销清理等功能，可接入 CodeX 与 Copilot。仅支持 Windows，作者声明未为大规模使用设计，存在账号风险免责声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI completions / responses 接口的本地 HTTP 服务
- 利用网页记忆管理复用会话，responses 模式只需发送增量
- 基于提示词工程实现 tool-calling
- pnpm auth 抓取浏览器凭证，支持 CDP 远程调试端口接入

## 适用场景

- 给 CodeX 或 VSCode Copilot 接入本地自定义模型端点
- 个人免费调用 DeepSeek 做聊天与代码任务
- 为 QQbot 等 nonebot 项目提供跨语言 HTTP 模型接口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4: 目标：实现个人免费的AI调用(如接入CodeX、Copilot、QQbot)，兼容OpenAI接口，具备工具执行的能力。个人练手（代码手写）
> L13: > 本项目调用的是 DeepSeek Web 接口，不是官方 `api.deepseek.com` API Key 接口。
> L111: ## HTTP 服务

## 星数曲线

```mermaid
xychart-beta
    title "madderscientist/WebAI2API 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 33 --> 39
    line [34, 38, 38]
```

2026-11-07 34 → 2026-12-07 38（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `34db66030e5c` · [字段定义](../../DATASET.md)*
