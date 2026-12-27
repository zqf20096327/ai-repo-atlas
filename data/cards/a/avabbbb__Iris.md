# avabbbb/Iris

⭐ 157 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/avabbbb/Iris) · [官网](https://iris.avabbbb.com) · 个人维护 · 中文 README

**人与 AI Agent 共同创作的图像视频无限画布工作台**

本地优先的 AI 无限画布应用：以节点方式组织图像、视频、音频与文本，节点级提示生成、裁剪/放大/去背景/蒙版编辑等工具、视频时间线编辑（Cut，目前未在 UI 挂载），内置 Agent 通过 iris_* 工具操作画布并带审批与预算闸门；Codex、Claude Code 等外部编码 Agent 经 CLI/MCP 读写同一画布。BYOK 模式自带模型密钥，项目数据存于浏览器 IndexedDB，无云同步承诺。提供 Web 版、Windows/macOS 桌面包（0.1.1 封测）与源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 Agent 通过 iris_* 工具操作画布，付费生成有成本预估与确认闸门
- 外部编码 Agent（Codex/Claude Code/DSH）经 iris CLI 与 stdio MCP 读写同一画布
- BYOK：RunningHub 图像+视频为已认证路径，OpenAI 兼容/Gemini/Seedance 为实验性
- 项目数据本地存储于浏览器（localforage/IndexedDB），Web 应用为纯静态

## 适用场景

- 在无限画布上以节点方式生成与编排图像视频素材
- 让 Codex/Claude Code 等 Agent 直接在画布上协助改稿
- 自带 API 密钥、数据保留在本地的 AIGC 工作流

## 场景标签

`编码 Agent` `图像生成` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L5:  An agent-native creative production workspace: the Canvas organizes assets and generation, Cut edits the video time
> L7:  Iris AI Canvas is an open-source, local-first AI infinite canvas for image and video generation, and the visual wor

## 星数曲线

```mermaid
xychart-beta
    title "avabbbb/Iris 星数(近 14 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 145 --> 157
    line [146, 147, 148, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 156]
```

2026-11-28 146 → 2026-12-27 156（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9dde198fb7f5` · [字段定义](../../DATASET.md)*
