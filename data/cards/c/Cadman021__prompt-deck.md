# Cadman021/prompt-deck

⭐ 11 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Cadman021/prompt-deck) · 个人维护 · 中文 README

**本地离线桌面工具：多模型并排提示与基准测试**

基于 Tauri 2 + React 构建的开源桌面应用，用于对本地 LLM 做并排提示与基准测试：同一提示可同时发给 2-4 个模型，实时流式输出并统计 TPS、TTFT 与总时长，结果存入本地 SQLite。通过扫描本地端口自动检测 Ollama、LM Studio 或 llama.cpp 服务器，也支持配置 OpenAI 兼容的云端提供商目录（36 家）。附带测试套件批量执行、Elo 排行榜、LLM 评委盲评、diff 视图、PDF/CSV/JSON 导出等功能。运行需自备至少一个本地 LLM 后端及 Rust、Node.js 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一提示并排运行 2-4 个模型，实时流式并统计 TPS/TTFT/总时长
- 自动扫描 Ollama(11434)、LM Studio(1234)、llama.cpp(8080) 本地端口并一键连接
- 36 家 OpenAI 兼容云提供商目录，API key 存于 OS 凭证库
- 结果保存本地 SQLite，支持 CSV/JSON/PDF 导出与整库备份恢复

## 适用场景

- 对比本地跑的多个模型在同一批提示下的速度表现
- 搭建可复现的提示测试套件并跨机器分享
- 长期跟踪模型速度趋势与回归

## 场景标签

`模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **PromptDeck** is a local, open-source desktop studio for prompting and benchmarking LLMs side-by-side — fully offli
> L7: Run the same prompt against multiple local models — via Ollama, LM Studio, or a `llama.cpp` server — watch them stre
> L40: - 🔌 **Multi-provider support** — connect to Ollama, LM Studio, or any `llama.cpp` server (OpenAI-compatible API)

## 星数曲线

```mermaid
xychart-beta
    title "Cadman021/prompt-deck 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-12-04", "2026-12-18", "2026-12-22"]
    y-axis "stars" 7 --> 12
    line [8, 10, 11, 11]
```

2026-10-18 8 → 2026-12-22 11（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b2588551d955` · [字段定义](../../DATASET.md)*
