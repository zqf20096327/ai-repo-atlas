# ginkida/gokin

⭐ 110 · Go · MIT · 推送 2026-11-03 · [GitHub](https://github.com/ginkida/gokin) · [官网](https://gokin.ginkida.dev) · 个人维护

**终端里的开源 AI 编码 CLI：自然语言操作代码库**

用 Go 编写的终端 AI 编码代理，通过自然语言理解代码库并执行文件操作、代码搜索、shell 命令、git 工作流与任务管理。支持三种提供方：GLM（默认）、DeepSeek（经 Anthropic 兼容 API）与 Ollama（本地运行）。宣称零遥测、密钥自动脱敏、强制 TLS、沙箱与三级权限控制；内置 59 个工具、支持 MCP、5 个并行 agent 共享内存。提供交互式 TUI 与无头/CI 模式（-p/--headless），支持 json/stream-json 输出、结构化输出校验、会话持久化与 /rewind 回退。需 Go 1.25+ 从源码构建或用安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个内置工具并支持 MCP 接入
- GLM/DeepSeek/Ollama 三种提供方，Ollama 支持完全本地离线运行
- 无头模式支持 json/stream-json 输出与 JSON Schema 结构化输出校验
- 会话持久化、检查点回退（/rewind）与 fork 会话

## 适用场景

- 在终端用自然语言解释、重构和修改项目代码
- 在 CI 脚本中无头运行测试修复或代码审查
- 通过 Ollama 在离线环境下使用本地模型编码

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  AI-powered coding agent for your terminal GLM · DeepSeek · Ollama — 100% open source
> L23: Most AI coding tools are closed-source, route your code through third-party servers, and give you zero control over
> L90: > Explain how auth works in this project

## 星数曲线

```mermaid
xychart-beta
    title "ginkida/gokin 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-29"]
    y-axis "stars" 106 --> 111
    line [107, 108, 107, 110, 110]
```

2026-10-27 107 → 2026-11-29 110（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `17a760fd5a7f` · [字段定义](../../DATASET.md)*
