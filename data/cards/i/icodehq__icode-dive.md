# icodehq/icode-dive

⭐ 536 · Go · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/icodehq/icode-dive) · [官网](https://icodehq.github.io/icode-dive/) · 组织维护

**本地优先的开源 computer-use 运行时与审批界面**

开源的本地优先 computer-use 运行时：浮动的 Dive Bar 输入目标，观察活动窗口并请求视觉模型规划动作，经 dry-run/review/auto 策略审批后在目标窗口执行，全程记录结构化事件与帧。核心逻辑在 Go sidecar 后通过 JSON-RPC 提供，Electron 仅作 UI 壳；支持 OpenAI/Anthropic 兼容端点及本地运行时。当前版本 v0.1.1，桌面桥覆盖 Windows、Linux X11 与 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dry-run/review/auto 三级审批策略与目标锚定的 Confirm Pill
- 本地 whisper.cpp 语音输入与内置 mock 模型离线运行
- JSON-RPC 2.0 sidecar 架构，Electron 仅作 UI 壳
- 运行历史本地 JSONL 存储，无遥测与账号

## 适用场景

- 让视觉模型按自然语言目标操作桌面并逐步审批
- 本地模型环境下离线执行 computer-use 任务
- 审计与回放自动化任务的每一步操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L27: iCode Dive is an open-source computer-use harness: a floating Dive Bar, an on-demand Console workspace, a transpare
> L35: - **Local-first, not cloud-locked.** Any OpenAI-compatible Chat Completions or Anthropic-compatible Messages endpoi
> L42: - **Agent-native.** Electron is a pure UI shell. All runtime logic lives behind a JSON-RPC 2.0 sidecar over NDJSON 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `83701f8f9d71` · [字段定义](../../DATASET.md)*
