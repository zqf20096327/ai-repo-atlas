# TahsinCr/webai-provider

⭐ 3 · C++ · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/TahsinCr/webai-provider) · [官网](https://pypi.org/project/webai-provider/) · 个人维护

**多语言 SDK：用浏览器会话调用 ChatGPT/Claude/Gemini/Grok**

以共享的 C99 ABI / C++20 原生核心（libwebaiprovider）为基础，为 ChatGPT、Claude、Gemini、Grok 的网页会话提供 C/C++20、Python、Rust、Node.js 四种语言的客户端 SDK，支持流式输出、会话历史、projects、附件、Deep Research 与语音转写。认证通过读取本地浏览器 cookie 或 CDP 提取实现（可选 browser-auth 附加包），凭证仅本地读取。模型可用性与功能取决于用户所订阅的网页 AI 账户等级，非官方关联项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 C99/C++20 原生核心支撑 C、Python、Rust、Node.js 四语言 SDK
- 浏览器 cookie 提取、CDP 捕获与交互式登录等本地认证方式
- 覆盖会话 CRUD、projects、附件、Deep Research 流程与流式语音转写
- Node.js 提供多平台预编译二进制，含 CMake 源码回退

## 适用场景

- 用已有的 ChatGPT/Claude/Gemini/Grok 网页订阅账号做脚本化对话与流式调用
- 在无官方 API key 的情况下通过本地浏览器会话接入模型
- 跨 Python/Rust/Node.js 项目复用统一的会话客户端逻辑

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L19: **One shared native core (`libwebaiprovider`) for ChatGPT, Claude, Gemini, and Grok web sessions across C/C++20, Py
> L21: Stop re-implementing fragile web protocols per language. WebAI Provider pairs a high-performance **C++20 / C99 ABI 
> L124:  - Native C++20 provider engines for **ChatGPT** (SSE + C++ Sentinel VM + PoW/FNV-1a/XOR), **Claude** (SSE + org d


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `16a13e75a0fb` · [字段定义](../../DATASET.md)*
