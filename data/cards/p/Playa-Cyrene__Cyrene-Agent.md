# Playa-Cyrene/Cyrene-Agent

⭐ 842 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Playa-Cyrene/Cyrene-Agent) · [官网](https://playaagentcyrene.online/) · 个人维护 · 中文 README

**以昔涟为角色的 Windows Live2D 桌面 AI 陪伴智能体**

基于 Electron + TypeScript 的桌面 AI Agent，围绕《崩坏：星穹铁道》昔涟角色提供 Live2D 桌面陪伴与角色化对话，包含 Chat/Work/Code/Learn 四种对话模式。核心机制为自研 CyreneHarness 主循环与 DMAE 记忆引擎（wiki/summary/embedding 三种记忆模式、L0-L2 分层），支持工具串联调用、MCP 扩展、插件系统与 npm SDK。聊天无需本地大模型，Embedding 增强功能可选装 BGE-M3。仅支持 Windows，源码构建需 Rust 与 Visual Studio Build Tools；角色 IP 资产禁止商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chat/Work/Code/Learn 四种对话模式，工具按需串联调用
- DMAE 记忆引擎：L0-L2 分层记忆、冲突检测、Worldbook 状态管理
- Live2D 角色渲染，集成多引擎 TTS/ASR 与语音通话
- 插件系统提供 npm SDK，支持 MCP（stdio/SSE/HTTP）扩展工具

## 适用场景

- 在桌面上与 Live2D 角色进行日常聊天和语音交流
- 让 AI 代理操作内置浏览器完成网页任务
- 绑定可信目录进行受限的代码协作与 LSP 语义查询
- 通过 Obsidian Vault 进行陪伴式学习和笔记整理

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Cyrene-Agent 是一个以《崩坏：星穹铁道》昔涟为核心角色的 Windows Live2D AI 桌面伴侣。**
> L14: > 将角色化聊天、个性化记忆、语音交互、工具调用与多平台接入整合在同一个桌面 Agent 中，
> L303: |Agent 核心|CyreneHarness 主循环 + CTA 会话轨迹 + Structured Output / Native Function Calling|

## 星数曲线

```mermaid
xychart-beta
    title "Playa-Cyrene/Cyrene-Agent 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-26"]
    y-axis "stars" 817 --> 845
    line [819, 820, 821, 822, 824, 826, 828, 832, 833, 835, 837, 838, 839, 841, 843, 843]
```

2026-11-27 819 → 2026-12-26 843（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f7089fc37109` · [字段定义](../../DATASET.md)*
