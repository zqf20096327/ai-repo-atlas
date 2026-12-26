# serhatandic/kuvo

⭐ 77 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://kuvo.run/code) · 个人维护

**给开发者的多模型编码代理桌面 harness，管理 bot 与多机运行**

Kuvo Code 是一个原生桌面应用（GPUI/Rust 构建），作为编码代理的 harness：opencode 未修改地作为其中一个编码代理，Claude Code、Codex、Grok Build、Antigravity 也可并行运行。按项目组织会话，提供 Git 变更检查、文件/终端/浏览器侧栏，代理可操作页面。接入方式包括已有订阅登录、API key 或免费模型。后台 box 在桌面关闭时继续运行会话、定时唤醒与群聊；多台计算机通过配对中继互联。不接受外部 PR，许可为 PolyForm Noncommercial。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容多个编码代理：opencode 内置，Claude Code/Codex/Grok Build/Antigravity 并行运行
- 任意模型接入：订阅登录、API key 或免费模型
- bot 支持定时自唤醒、群聊与记忆，可部署在自有服务器
- 代理可使用浏览器页面交互，每步可见

## 适用场景

- 在自己的 Mac 或服务器上运行常驻编码 bot
- 按项目管理多个代理会话并检查 Git 变更
- 在多台计算机间切换代理会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Kuvo Code is a native harness for coding agents that works with any
> L27: - **Bots.** AI teammates with a name, a look and one job each, like keeping
> L74: - **opencode is one coding agent**, unmodified: the computer's own install,

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-26"]
    y-axis "stars" 75 --> 78
    line [76, 77, 77]
```

2026-11-27 76 → 2026-12-26 77（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c40ec4a43d22` · [字段定义](../../DATASET.md)*
