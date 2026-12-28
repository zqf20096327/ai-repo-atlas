# HamsterKun/Agent-Parliaments

⭐ 26 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/HamsterKun/Agent-Parliaments) · [官网](https://github.com/HamsterKun/Agent-Parliaments/releases/latest) · 个人维护 · 中文 README

**让多个本地 AI Coding Agent 圆桌辩论并投票达成共识的桌面应用**

基于 Electron 的 Windows 桌面应用，调度本机已安装、已登录的 CLI Agent（Codex、Claude Code、DeepSeek、Antigravity、Kimi Code、Qwen Code、Grok Build 等）。讨论模式中各席位独立提案、交叉评审、投票表决，全票通过才交付；代码模式下按规划、实现、自动运行测试、审查真实 diff 的循环开发，打回重写直至全员同意。流程编辑器支持积木式自定义会议环节与表决规则，记录仅存本机。目前仅支持 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 背对背盲提、交叉评审、全票表决的议会式讨论流程
- 代码模式自动跑测试并审查真实 diff，打回不通过改动
- 积木式流程编辑器与红蓝攻防、人类拍板等内置流程
- 兼容 OpenAI 接口的自定义 API，Agent 可应用内一键安装

## 适用场景

- 同一问题让多家 Agent 各写方案后互相挑刺再定稿
- 让多个 Agent 组成开发组改代码并互相审查后交付
- 方案评审或风险排查时用红蓝攻防流程并由人工拍板

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Agent Parliaments：多个 Agent 独立提案、交叉评审、全票表决并交付成果；代码模式下规划、实现、运行检查、审查改动后交付
> L137: 除自定义 API 外，以上 Agent 都可以在应用内一键安装。Codex、Claude Code、WorkBuddy，以及 Kimi Code、Qwen Code、Grok Build（命令行支持时）在同一个讨论组里会接着上次

## 星数曲线

```mermaid
xychart-beta
    title "HamsterKun/Agent-Parliaments 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 28
    line [5, 9, 11, 14, 16, 19, 23, 25, 26]
```

2026-12-14 5 → 2026-12-28 26（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `12bd9435c64d` · [字段定义](../../DATASET.md)*
