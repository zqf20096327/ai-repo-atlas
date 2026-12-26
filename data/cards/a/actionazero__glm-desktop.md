# actionazero/glm-desktop

⭐ 4 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/actionazero/glm-desktop) · [官网](https://actionazero.github.io/glm-desktop/) · 个人维护

**Linux 本地优先的私有 AI 助手桌面应用（Tauri/Rust）**

面向 Linux（Omarchy、BigLinux/KDE Plasma）的本地优先 AI 助手桌面应用，默认私有：API 密钥存于系统密钥环，云端默认关闭。核心机制包括内部任务调度（DAG + git worktree、重启后恢复、确定性验证命令）、17 个 CLI 代理适配器组成的舰队、可拆分的本地规划器（gemma4:e2b、lfm3:1.7b，需通过 5 目标容量验证）、36 项技能、52 个工具与 9 个 MCP 服务器、本地 RAG（BM25+嵌入）、Piper/Whisper 语音与 Computer Use。提供一键安装脚本、Arch 包与 AppImage，要求 glibc ≥ 2.39。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内部任务系统：DAG 规划、按任务创建 worktree、重启后恢复、确定性验证
- 17 个 headless 代理适配器与本地规划器容量验证（阈值 3/5）
- 本地文档 RAG（BM25+嵌入 RRF）、OCR Tesseract、Whisper/Piper 语音
- 本地 OpenAI 兼容 API 服务器与 CLI（glm doctor/chat/serve 等）

## 适用场景

- 在 Omarchy/BigLinux 上搭建不联网的本地 AI 助手工作台
- 用本地模型自动执行多步骤代码任务并校验结果
- 本地管理 PDF/DOCX 等文档并做带出处的检索问答
- 通过 MCP 与工具集扩展桌面的自动化能力

## 场景标签

`AI 助手` `编码 Agent` `文档问答` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **L'assistant IA local, privé par défaut — pour Linux, Omarchy et BigLinux (KDE Plasma).**
> L48: |**🧭 Missions internes**|Le cœur de GLM Desktop : `run_mission` planifie un DAG, crée un worktree par tâche, intègr
> L50: |**💬 Chat multi-providers**|Ollama local, OpenAI-compatible, Anthropic, Google Gemini : streaming, raisonnement, Ma

## 星数曲线

```mermaid
xychart-beta
    title "actionazero/glm-desktop 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-24 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5659fe17d6a2` · [字段定义](../../DATASET.md)*
