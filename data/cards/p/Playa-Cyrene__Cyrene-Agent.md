# Playa-Cyrene/Cyrene-Agent

⭐ 843 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Playa-Cyrene/Cyrene-Agent) · [官网](https://playaagentcyrene.online/) · 组织维护 · 中文 README

**以《星穹铁道》昔涟为角色的 Windows Live2D 桌面 AI 伴侣**

基于 Electron + TypeScript 的桌面 Live2D 智能体，围绕昔涟角色设定整合自研 CyreneHarness 引擎与 DMAE 记忆引擎，提供 Chat/Work/Code/Learn 四种对话模式，覆盖联网搜索、浏览器操作、文件处理、代码工具（LSP + 受限命令执行）、语音 TTS/ASR、个性化记忆、RAG 知识库与 MCP/插件扩展，并可接入飞书、微信 iLink 与 QQ 渠道。运行于 Windows 10/11，需 Node.js 24 + pnpm；无需本地大语言模型，可选安装 BGE-M3 Embedding 模型启用增强功能。角色 IP 与美术资产不属 MIT 授权且禁止商业使用。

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

- 四种对话模式：Chat 角色聊天、Work 工具串联、Code 目录绑定 + LSP + 权限审批、Learn Obsidian Vault 学习陪伴
- 个性化记忆：wiki/summary/embedding 三模式与 L0/L1/L2 分层、DMAE Worldbook 条目生命周期管理
- 语音交互：多 TTS 引擎（Mossland/MiniMax/MiMo/GPT-SoVITS）、ASR 与完整语音通话状态流
- 插件系统与 Skill 系统：本地插件包 + npm SDK，MCP（stdio/SSE/HTTP）接入外部工具

## 适用场景

- 在桌面上常驻一个 Live2D 角色进行日常聊天与陪伴
- 通过对话让助手串联搜索、浏览器操作与文档生成完成任务
- 在绑定目录内进行带权限审批的代码读写与语义查询
- 绑定 Obsidian Vault 做陪伴式学习、笔记整理与练习生成

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L10: **Cyrene-Agent 是一个以《崩坏：星穹铁道》昔涟为核心角色的 Windows Live2D AI 桌面伴侣。**
> L15: > 支持日常聊天（Chat）、辅助工作（Work）、代码协作（Code）、学习陪伴（Learn）四种对话模式。
> L303: |Agent 核心|CyreneHarness 主循环 + CTA 会话轨迹 + Structured Output / Native Function Calling|

## 星数曲线

```mermaid
xychart-beta
    title "Playa-Cyrene/Cyrene-Agent 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 814 --> 845
    line [816, 819, 820, 821, 822, 824, 826, 828, 832, 833, 835, 837, 838, 839, 841, 843, 843]
```

2026-11-26 816 → 2026-12-25 843（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cc8cb574aed4` · [字段定义](../../DATASET.md)*
