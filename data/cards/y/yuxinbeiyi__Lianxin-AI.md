# yuxinbeiyi/Lianxin-AI

⭐ 18 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yuxinbeiyi/Lianxin-AI) · 个人维护 · 中文 README

**Windows 桌面 AI 陪伴助手：持久记忆+情绪状态+主动行为**

以 Python 后端（api_server.py + LiteLLM）和 React + TypeScript + Vite + Tauri 2 前端构成的 Windows 桌面 AI 陪伴应用，面向个人用户。核心机制包括：Prism Memory 分层本地记忆（事实记忆、五元组知识图谱、语义检索、工作记忆）、瞬忆主动联想层、Ripple 五轴情绪与关系状态模型、可编辑人格档案、决策中枢做 chat/agent 路由。支持工具调用、Skills/MCP 扩展、QQ/微信桥接，旧 PyQt5 界面已于 2026-11-12 移除，部分后端线程模块仍在迁移中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prism Memory 分层本地记忆：事实分类、五元组知识图谱、语义检索
- 瞬忆机制：未主动提问时检索相关长期记忆并决策是否提及
- Ripple 情绪系统：五个情感轴加慢变关系层（信任/亲密/破裂/修复）
- 决策中枢支持本地 d3-edge 模型或云端决策模型，带预算与回退规则

## 适用场景

- 作为有持久记忆和情绪连续性的桌面 AI 伴侣日常对话
- 通过 Live2D 窗口、语音或视频通话与 AI 角色交互
- 借助自习室、番茄钟、提醒和主动陪伴功能辅助日常作息
- 通过 QQ/微信桥接让 AI 角色在聊天软件中回消息

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L14: > A Windows desktop AI companion with persistent memory, emotional state, editable personas, and proactive behavior
> L38: |Model providers|DeepSeek, Agnes AI, OpenAI-compatible endpoints, and local Ollama models|
> L124: 2. `AgentCore` combines the active persona, relevant memory, current state, emotional context, and only the tools 

## 星数曲线

```mermaid
xychart-beta
    title "yuxinbeiyi/Lianxin-AI 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-23", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-04 16 → 2027-01-02 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `37ff47dc8dff` · [字段定义](../../DATASET.md)*
