# peg/rampart

⭐ 94 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/peg/rampart) · [官网](https://rampart.sh) · 个人维护

**本地模型编码 agent 的护栏：先审命令再放行**

面向运行在本地模型上的编码 agent 的安全护栏工具：agent 读取文件、执行命令、发起网络调用前，Rampart 依据本机 YAML 规则对每个动作给出 deny/ask/allow 判定，并保留可实时查看的决策日志。通过 rampart launch 启动 agent 时安装并验证 hooks；需配合 Ollama、llama.cpp 或 LM Studio 等本地运行时使用。README 明确其不是沙箱，只可见 agent hooks 暴露的内容。提供 macOS/Linux/Windows 安装脚本及 Homebrew、Go 等其他安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 动作前置检查：deny/ask/allow 三态判定，规则为本机 YAML
- 决策日志可实时追踪（rampart log --follow）
- launch 安装 hooks 并验证阻断后启动 agent
- 无需模型调用、不外发流量

## 适用场景

- 本地模型上运行 Claude Code/Codex 时拦截敏感文件读取与高危命令
- 对生产环境操作类命令设置为需人工确认
- 审计编码 agent 的动作决策记录

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L12: A coding agent on a local model reads files, runs commands and calls the
> L41: `opencode` and `pi`. To use llama.cpp or LM Studio with Claude Code or Codex, add

## 星数曲线

```mermaid
xychart-beta
    title "peg/rampart 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-07", "2026-12-19"]
    y-axis "stars" 91 --> 95
    line [92, 93, 94, 94]
```

2026-11-20 92 → 2026-12-19 94（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `830c98da801b` · [字段定义](../../DATASET.md)*
