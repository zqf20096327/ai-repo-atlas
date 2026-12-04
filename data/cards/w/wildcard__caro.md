# wildcard/caro

⭐ 41 · Rust · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/wildcard/caro) · [官网](https://caro.sh/) · 组织维护

**把自然语言转成安全 POSIX 命令的本地 LLM CLI**

Rust 编写的 CLI，将自然语言描述转换为 POSIX shell 命令，单二进制分发并内嵌模型（Apple Silicon 走 MLX，其他走 CPU）。生成前经 5 层安全校验（内置危险模式、CVE 规则、自定义模式等）并分级风险、需用户确认；支持多后端（embedded、Ollama、vLLM、Exo 等）自动回退，输出 JSON/YAML/Plain。提供 .caro 任务文件 DSL 与 CaroML 任务运行器，可作为其他 coder agent 的工具被调用（Claude Code 技能已可用，MCP/OpenAI 端点在开发中）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌模型本地推理，单二进制分发，隐私不上传
- 52+ 危险命令模式校验与分级确认的执行安全层
- 平台感知生成：检测 OS、架构、shell 与可用命令
- 多后端支持（embedded/MLX、Ollama、vLLM、Exo 等）与混合隐私后端

## 适用场景

- 在终端用自然语言生成 shell 命令并确认后执行
- 为 agent/IDE 的 shell 调用提供命令级安全校验层
- 用 .caro 文件提交意图并生成跨平台 runbook

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: **caro** (formerly **cmdai**) converts natural language descriptions into safe POSIX shell commands using local LLM
> L78: - 🧠 **Local LLM inference** - Embedded models optimized for Apple Silicon (MLX) and CPU

## 星数曲线

```mermaid
xychart-beta
    title "wildcard/caro 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-18", "2026-12-04"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-11-01 40 → 2026-12-04 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e56650dc38a4` · [字段定义](../../DATASET.md)*
