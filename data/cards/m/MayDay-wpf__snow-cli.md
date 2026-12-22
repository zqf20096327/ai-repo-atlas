# MayDay-wpf/snow-cli

⭐ 1,041 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/MayDay-wpf/snow-cli) · 个人维护 · 中文 README

**终端里的 AI 编程智能体，兼容多家模型 API**

Snow CLI 是运行在终端的 AI 编程智能体：通过 API 接入 Deepseek、OpenAI、Gemini、Claude 等模型，在命令行中执行代码生成与代理式编程任务。功能包括子代理管理、MCP 服务接入、LSP 集成、异步任务、SSE 服务模式、多代理团队协作、漏洞分析模式与 Claude Code Skills 兼容。通过 npm 全局安装，要求 Node.js >= 18；另有桌面客户端 Snow App 与 VSCode/JetBrains 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时兼容 Deepseek、OpenAI、Gemini、Claude 等模型 API
- 支持 MCP 服务管理、LSP 集成与子代理/多代理团队协作
- 提供 Headless 模式、异步任务与 SSE 服务端集成
- 兼容 Claude Code Skills，附带 VSCode/JetBrains 扩展

## 适用场景

- 在终端中用自然语言驱动 AI 完成编码任务
- 配置多个模型供应商的 API 进行代理式编程
- 通过 MCP/LSP 集成扩展代码库上下文能力
- 团队模式下并行执行多代理任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: _Agentic coding in your terminal_
> L68: npm install -g snow-ai
> L91: - Third-Party Relay Configuration - Claude Code relay, Codex relay, custom headers configuration

## 星数曲线

```mermaid
xychart-beta
    title "MayDay-wpf/snow-cli 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-22"]
    y-axis "stars" 1038 --> 1077
    line [1067, 1069, 1071, 1072, 1071, 1072, 1071, 1073, 1074, 1041, 1041]
```

2026-11-23 1,067 → 2026-12-22 1,041（-26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `11cca608492f` · [字段定义](../../DATASET.md)*
