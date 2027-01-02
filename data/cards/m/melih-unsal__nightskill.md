# melih-unsal/nightskill

⭐ 91 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/melih-unsal/nightskill) · [官网](https://nightskill.web.app/) · 个人维护

**为 Claude Code 等 agent 减少重复发送、复用已完成任务的工具**

以设置与 hooks 形式接入 Claude Code、Codex、Gemini CLI、Cursor 等 agent，读取本地会话、git 历史与代码，收起未使用的工具描述、按项目记忆定位代码位置、设置缓存时长，并把可重复的任务固化为无模型运行的脚本。附带的屏幕探索功能可将无 API 的网页与桌面应用转换为 MCP 工具。提供桌面版供非开发者使用；Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地会话后收起未用工具描述，按需自动恢复
- 无模型的项目定位加 agent 小模型的两次检索
- 重复任务固化为一次调用、无模型运行的脚本
- 通过屏幕探索将无 API 的应用转为 MCP 工具，已提供 23 个应用的工具

## 适用场景

- 降低 agent 编码会话的 token 消耗与步骤数
- 把无 API 的内部管理面板接入 Claude Code 操作
- 为 GIMP、LibreOffice 等桌面应用生成可调用工具

## 场景标签

`Agent 框架` `GUI 自动化` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A copilot for Claude Code, Codex, Gemini CLI, Cursor and OpenClaw. It learns from your sessions, and the next ones 
> L36: An agent sends everything so far again with each step. nightskill makes that less, and the steps fewer, from your o
> L48: Nothing stands between your agent and its model. It is settings and hooks, and your sessions stay on your computer.

## 星数曲线

```mermaid
xychart-beta
    title "melih-unsal/nightskill 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 31 --> 94
    line [36, 43, 49, 56, 62, 71, 79, 85, 86, 87, 88, 89, 89]
```

2026-12-18 36 → 2027-01-02 89（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `817778e9ff36` · [字段定义](../../DATASET.md)*
