# gooderno1/codex-gemini-relay

⭐ 3 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/gooderno1/codex-gemini-relay) · 个人维护 · 中文 README

**Codex 桌面插件：Gemini 聊需求定计划，Codex 执行并验收**

运行在 macOS 与 Windows 上的非官方 Codex 桌面插件（v1.1.0）：在同一聊天里通过 Antigravity CLI（agy）与 Gemini 沟通需求、拟定计划，将实现交给 Codex 执行，再由 agy 对照需求验收。支持 /agy、/kiro、/crew 等入口命令、「agy 全量执行」模式与三项 Hooks 核验，附 Mac 菜单栏看板与 Windows 托盘额度卡。安装依赖 Git、Node.js（内置 SQLite）、Codex 桌面端及 Antigravity/Kiro CLI，使用个人订阅登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一聊天内 Gemini（agy）规划、Codex 执行、agy 验收的接力流程
- 支持 /kiro 单次/持续接待与 /crew Windows 后台作业
- Mac 菜单栏看板与 Windows 托盘额度卡、更新窗口
- 三项 Hooks 逐项核验，状态与回执保存在本地 SQLite

## 适用场景

- 在 Codex 聊天里用自然语言交代任务，由 Gemini 沟通需求、Codex 动手
- 让 agy 对照需求验收 Codex 的执行结果并要求补做
- 通过托盘或菜单栏查看订阅额度并检查插件更新

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **和 Gemini 把需求聊明白，让 Codex 动手，最后回到同一个聊天验收。** 这是一个运行在 macOS 和 Windows 上的非官方 Codex 桌面插件，当前版本为 `1.1.0`。
> L9: 做这个插件，是因为用 GPT-6.2 写代码时有个很具体的烦恼：活儿能干，话却常常说得难懂。用 Antigravity CLI（反重力，命令名 `agy`）里的 Gemini 聊需求、定计划，把实现留给 Codex，就不用在两个窗口
> L35: 需要 Git、带内置 SQLite 的 Node.js（推荐 24 LTS，也支持 22.x 从 22.13 起及 23.4 以上版本）、Codex 桌面端和 CLI，以及 Antigravity CLI 或 Kiro CLI。使

## 星数曲线

```mermaid
xychart-beta
    title "gooderno1/codex-gemini-relay 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9cc03e153d58` · [字段定义](../../DATASET.md)*
