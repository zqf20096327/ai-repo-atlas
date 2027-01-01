# TryllEngine/tryll-unreal-plugin

⭐ 13 · C++ · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/TryllEngine/tryll-unreal-plugin) · [官网](https://www.tryllengine.com) · 组织维护

**UE5 游戏在本机运行 LLM/语音模型的插件（Windows x64）**

Tryll for Unreal Engine 提供一组 UE5 插件，把语言模型、语音识别与语音合成模型运行在玩家本机，并通过工作流驱动的 agent 接入游戏，支持 NPC 与 MetaHuman 口型同步。包含 TryllClient 主插件、可选的 MetaHumanLipSync 与 MCP 插件，随发布 zip 提供 UE 5.7/5.8 预编译版本，也可从源码安装；打包游戏需要 C++ 工程与 Visual Studio 2022。平台仅支持 Windows x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在玩家本机运行 LLM、语音转文本与文本转语音模型
- 工作流驱动的 agent 接入游戏 NPC
- MetaHuman 口型同步插件（可选）
- MCP 插件让 AI 编码 agent 通过编辑器创建和检查工作流

## 适用场景

- 在 UE5 游戏中实现本机运行的 AI NPC 对话
- 让 NPC 语音与本机语音模型联动并驱动 MetaHuman 口型
- 用 MCP 让 AI 编码 agent 在编辑器里搭建 Tryll 工作流

## 场景标签

`语音合成` `语音识别` `推理引擎` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: Tryll runs language, speech-to-text and text-to-speech models on the player's own machine, and
> L14: |`TryllClient/`|The Tryll client: agents, workflows, speech, the editor windows, and the Tryll server|—|

## 星数曲线

```mermaid
xychart-beta
    title "TryllEngine/tryll-unreal-plugin 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-04", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-03 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `e2e48a10f7e3` · [字段定义](../../DATASET.md)*
