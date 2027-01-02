# hackafterdark/phosphor

⭐ 24 · C · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/hackafterdark/phosphor) · 个人维护

**为开发者提供安全加固的终端 AI 编码代理运行时**

基于 Go 构建的终端 agentic runtime，主要定位为编码代理。安全方面在 shell 解释器层实施纵深防御：文件系统边界、命令白名单、环境变量过滤；集成 tree-sitter 提供 AST 感知编辑与结构化搜索；内置 OpenTelemetry 可观测性。支持云端与本地推理后端，可通过环境变量或 provider 配置激活。作者声明其为研究/参考项目而非商业项目，采用 FSL-1.1-MIT 许可，构建需 C 编译器与 Go 1.21+，禁用 CGO 时 tree-sitter 功能被排除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- shell 解释器层纵深防御：文件系统边界、命令白名单、环境变量过滤
- tree-sitter 集成实现 AST 感知编辑与结构化搜索
- 原生 OpenTelemetry 插桩记录 agent 行为
- 云端 provider 内置定义，本地模型经 OpenAI 兼容接口接入

## 适用场景

- 在本地推理引擎上运行 AI 编码代理进行实验
- 需要对 agent 文件操作与命令执行做沙箱限制的编码场景
- 通过 OpenTelemetry 审计自主 agent 的行为轨迹
- 在脚本与 CI 中以非交互方式运行 agent 提示

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Phosphor is a terminal-based, hardened agentic runtime built in Go, designed for developers who demand full visibili
> L15: 1. **Hardened Security:** A defense-in-depth model that enforces filesystem bounds, command allow-lists, and enviro
> L33: Local models (llama.cpp, vLLM, Ollama, LM Studio, anything OpenAI-compatible)

## 星数曲线

```mermaid
xychart-beta
    title "hackafterdark/phosphor 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 25
    line [19, 20, 21, 22, 23, 24, 24]
```

2026-12-14 19 → 2027-01-02 24（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `40642051cca4` · [字段定义](../../DATASET.md)*
