# avabbbb/Iris

⭐ 154 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/avabbbb/Iris) · [官网](https://iris.avabbbb.com) · 个人维护 · 中文 README

**人与 Agent 共创的无限画布工作台，本地优先 BYOK 生成图像/视频**

开源的 AgentOS 式创作工作区，分 Chat/Canvas/Connections 三个标签：无限画布以图像、视频、音频、文本节点组织素材与生成，节点级提示、@引用与逐节点模型选择；内置 Agent 通过 iris_* 工具调用与 UI 相同的业务函数操作画布，带读写执行三级审批、花费与删除硬门槛、后台任务账本与按需 Skill 加载；同时提供 iris CLI、MCP 与 Claude Code/Codex 等外部编码 Agent 接入。项目数据存于浏览器（IndexedDB），API 密钥存本地加密库，模型服务由用户自带密钥（BYOK）。Web 版为纯静态应用，Windows/macOS 提供桌面构建（0.1.1 封测）；Cut 视频编辑器自 2026-12-01 起未在 UI 挂载。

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

- 内置 Agent 通过 iris_* 工具与人编辑同一可见画布状态
- BYOK：OpenAI-compatible、Gemini、Seedance、RunningHub 等服务自带密钥
- 本地优先：项目数据存浏览器 IndexedDB，密钥存加密本地库
- iris CLI + stdio MCP 接入 Codex/Claude Code 等外部 Agent

## 适用场景

- 在无限画布上组织图像/视频生成与节点级编辑
- 让编码 Agent（Codex/Claude Code）按 Skill 驱动画布工作流
- 自带模型密钥进行本地优先的 AIGC 创作

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  An agent-native creative production workspace: the Canvas organizes assets and generation, Cut edits the video time
> L44: - Image, video, audio, text / note and script nodes; prompt directly on a node, `@`-mention connected references, p
> L63: - BYOK: RunningHub image + video is the only provider path in certification (**Beta, pending certification**); Open

## 星数曲线

```mermaid
xychart-beta
    title "avabbbb/Iris 星数(近 14 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 144 --> 155
    line [146, 145, 146, 147, 148, 147, 148, 149, 150, 151, 152, 153, 154, 154]
```

2026-11-21 146 → 2026-12-20 154（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `69956028f89f` · [字段定义](../../DATASET.md)*
