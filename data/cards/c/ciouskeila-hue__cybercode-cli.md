# ciouskeila-hue/cybercode-cli

⭐ 46 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ciouskeila-hue/cybercode-cli) · 个人维护

**终端里的开源 AI 编码 agent，读写代码并执行命令**

基于 Claw Code（v0.1.210，MIT）重新分发的 Rust 终端编码 agent，原 CyberCode 代码库已整体移除。提供交互式 REPL 与一次性 prompt 模式，可读取/编辑文件、运行 shell 命令、搜索代码，并有权限模式、可恢复会话、JSON 自动化输出、插件/技能/MCP 与 /doctor 健康检查。需 Rust 工具链从源码构建；默认接入 l0veyou 供应商，也可配 Anthropic API key 或任意 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 交互式 REPL 与一次性 prompt 两种使用模式
- 文件读写、shell 命令执行、代码搜索，带三种权限模式
- 支持 Anthropic API key 与任意 OpenAI 兼容端点（含本地 Ollama/LM Studio/llama.cpp）
- 插件、技能、MCP 与 /doctor 健康检查

## 适用场景

- 在终端用自然语言完成代码修改与代码库解读
- 通过 JSON 输出把编码 agent 接入自动化流程
- 用本地 OpenAI 兼容服务端运行编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: ### A free, open-source AI coding agent for your terminal
> L18: - Interactive terminal REPL for coding tasks, plus one-shot prompt mode
> L25:  OpenAI-compatible endpoint (including local Ollama / LM Studio /

## 星数曲线

```mermaid
xychart-beta
    title "ciouskeila-hue/cybercode-cli 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-13", "2026-12-23"]
    y-axis "stars" 44 --> 47
    line [46, 45, 46, 46]
```

2026-11-24 46 → 2026-12-23 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3fb09f80b37a` · [字段定义](../../DATASET.md)*
