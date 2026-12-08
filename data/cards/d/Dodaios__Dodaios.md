# Dodaios/Dodaios

⭐ 485 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Dodaios/Dodaios) · [官网](https://dodaios.ai) · 个人维护 · 中文 README

**本地开源桌面助手：统一调度多个编码 agent 与模型**

面向每天使用多个 AI 编码工具的用户，把聊天、语音、文档与各编码 agent 收进一个本地工作区：语音或文字请求被转成基于代码库的 brief，在隔离 Git worktree 中并行运行最多四个编码线程，并对 diff 做测试删除、lint 禁用等独立校验后汇报。支持 10 个编码 agent 与 11 类模型提供方，用户自带订阅或 API key 登录，本地不售卖模型访问。附带可编辑文档/幻灯片节点、内置浏览器、48 个插件与 MCP 接入，以及基于固定 judge kernel 的自我调优机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 最多四条编码线程并行运行于隔离 Git worktree
- 对编码 agent 产出做 diff 校验并检查 GitHub CI 后给出裁定
- 唤醒词与听写可在本地运行、无需 API key
- 基于固定 judge kernel 的自我调优，带 Stop/Take back/Lock 控制

## 适用场景

- 把分散在各窗口的 AI 编码工具收进一个本地工作区
- 用语音下达编码任务并自动分配给多个 agent 并行执行
- 用自有订阅和 key 接入不同厂商模型并随时替换

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L53: Dodaios is a locally installed, open-source desktop app (and headless server) for Windows, macOS and Linux. Instead
> L65: Out of the box it works with **10 coding agents** (Claude Code, Codex, Cursor CLI, OpenCode, Kimi Code, GLM Coding 
> L57: Speak the goal — by wake word, live spoken conversation or dictation into any app — or type whenever you prefer (wa

## 星数曲线

```mermaid
xychart-beta
    title "Dodaios/Dodaios 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 332 --> 496
    line [345, 360, 361, 365, 371, 377, 386, 389, 404, 421, 437, 445, 449, 453, 455, 459, 460, 462, 465, 469, 473, 475, 477, 480, 482, 483, 483]
```

2026-11-08 345 → 2026-12-08 483（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `da4a44429036` · [字段定义](../../DATASET.md)*
