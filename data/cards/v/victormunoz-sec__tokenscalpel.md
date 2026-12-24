# victormunoz-sec/tokenscalpel

⭐ 12 · JavaScript · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/victormunoz-sec/tokenscalpel) · 个人维护

**面向 AI 编码代理的 token 削减 CLI：结构性大纲与日志压缩**

纯 Node.js（≥20、零 npm 依赖）命令行工具集，面向使用 AI 编码代理的工程团队：outline.mjs 生成文件符号地图与精确函数切片（--slice/--diff/--refs），shell-diet.mjs 压缩终端/测试输出并在重复运行时仅显示变更行，pauli-select.mjs 跨文件选取非冗余片段，另有 HMAS-DSL 协议压缩与 E1–E4 模型崩溃测试评估脚本。通过向 CLAUDE.md/AGENTS.md 追加规则或 hooks 集成到代理工作流。基于 tiktoken BPE 的基准数据在 README 中给出；默认拒绝处理 .env、密钥等敏感文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件符号大纲与精确块端切片（--slice/--diff/--refs），支持 JS/TS、Python、HTML、Markdown
- shell-diet 压缩长输出并在重复运行时只显示变更行（Delta Mode）
- Pauli 跨文件非冗余片段选择器与 HMAS-DSL 协议压缩
- E1–E4 可变模型崩溃测试矩阵，支持 --ollama 本地模型评估

## 适用场景

- 让 Claude Code/Cursor 等代理读文件前先看大纲、按需切片以减少 token 消耗
- 压缩测试与构建日志，重复运行时只查看新增输出
- 模型实验室在上线代理前对 3B–8B 模型做崩溃测试
- 多代理协作场景采用 HMAS-DSL 降低协调 token 开销

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L13: TokenScalpel sits in front of your files and terminal with **0 dependencies** (`Node.js >= 20`, no `npm install` ne
> L104: 1. **In Claude Code / OpenCode / Cursor / Antigravity:**

## 星数曲线

```mermaid
xychart-beta
    title "victormunoz-sec/tokenscalpel 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5 --> 13
    line [6, 11, 12, 12]
```

2026-12-09 6 → 2026-12-24 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `9626b3c31fed` · [字段定义](../../DATASET.md)*
