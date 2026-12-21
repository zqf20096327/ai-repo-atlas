# rawmemory/raw-memory

⭐ 3 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/rawmemory/raw-memory) · [官网](https://rawmemory.app) · 组织维护 · 中文 README

**为 AI Agent 提供本地优先记忆引擎与 macOS 客户端**

本地优先的记忆引擎与 macOS 桌面应用：把 Watch 语音、剪贴板、浏览器阅读、AI 聊天记录等 9 类增量来源采集进本地 SQLite（FTS5 + BM25+RRF）与用户持有的 Markdown Vault。记忆带 evidence_ids 可溯源，Vault 按 T1/T2/T3 分级并以 AES-256-GCM 加密、Touch ID 审批。通过 CLI Skill 或 7 工具 Compact MCP 接入 11 种 Agent 客户端，支持 ChatGPT 与 Claude Web 存档导入，附带 LoCoMo/LongMemEval 评测工具链。仅支持 macOS 14+，Agent 推理如用托管模型仍会将片段发给该服务商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 SQLite BM25+RRF 检索引擎，v0.3 检索延迟 1.93 ms p50（项目自报）
- AES-256-GCM 逐条加密 Vault，T1/T2/T3 分级访问与 Blind Fill
- 7 工具 Compact MCP 与 11 个 Agent 集成预设（9 CLI Skill + 2 Lite MCP）
- 内置 LoCoMo / LongMemEval 评测 harness 与本地 Workbench UI

## 适用场景

- 让多个 AI Agent 共享和回忆跨设备的个人上下文
- 本地保存聊天、剪贴板、网页阅读记录并供 Agent 检索
- 对敏感凭据做分级加密存储，避免明文返回给 Agent
- 复现 LoCoMo / LongMemEval 记忆基准评测

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Capture Watch voice, Mac clipboard, browser reads, focus, plugins &amp; 11 AI tools into local SQLite and user-own
> L29: |**Core Engine &amp; CLI / MCP**|`packages/hub/` · `packages/collectors/`|`L0–L4` SQLite FTS5 Hybrid BM25+RRF engin
> L140: Open **Workbench → Connect Agents** at `http://127.0.0.1:8765/`. On `main`, the 11 agent integration presets defau

## 星数曲线

```mermaid
xychart-beta
    title "rawmemory/raw-memory 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `26b076ccd208` · [字段定义](../../DATASET.md)*
