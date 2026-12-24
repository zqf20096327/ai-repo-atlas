# HamsterKun/Agent-Parliaments

⭐ 23 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/HamsterKun/Agent-Parliaments) · [官网](https://github.com/HamsterKun/Agent-Parliaments/releases/latest) · 个人维护 · 中文 README

**让本地多个 AI Coding Agent 开会讨论并共识交付的桌面应用**

基于 Electron 的 Windows 桌面应用，把本机已安装的各家 Coding Agent CLI（Codex、Claude Code、Antigravity、DeepSeek、WorkBuddy 等）拉进同一讨论组：成员盲提方案、交叉评审、投票表决，全票通过后交付；提供流程编辑器自定义会议环节（盲提、红蓝攻防、人类拍板等）及内置流程模板。代码模式下分规划、实现、自动跑测试、审查真实 diff、打回重写五步。记录仅存本机，默认匿名启动统计可关闭。仅提供 Windows 安装包，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 背对背提案、交叉评审、可配置通过阈值（全票/过半/三分之二）的表决机制
- 积木式流程编辑器与 5 套内置流程模板，支持自定义提示词环节
- 代码模式下自动运行测试、对照真实 diff 审查、可一键撤销全部改动
- 尚未安装的 Agent 可在应用内一键安装，引擎面板管理登录与模型

## 适用场景

- 同一问题让多家 Agent 各写方案并互相挑刺后拿到共识答案
- 让一个 Agent 写代码、其他 Agent 审查真实改动后再合入
- 在关键节点人工拍板的红蓝攻防方案评审

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19:  Agent Parliaments：多个 Agent 独立提案、交叉评审、全票表决并交付成果；代码模式下规划、实现、运行检查、审查改动后交付
> L28: 用的是你已经安装、已经登录的 Agent，记录只存在本机，不经过任何中间服务器。还没装的 Agent，在应用里一键安装。
> L130: |**自定义 API**|任何兼容 OpenAI 接口的模型服务，填上地址和密钥即可|

## 星数曲线

```mermaid
xychart-beta
    title "HamsterKun/Agent-Parliaments 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 4 --> 20
    line [5, 9, 11, 14, 16, 19, 19]
```

2026-12-14 5 → 2026-12-24 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f12cfb1cb8b0` · [字段定义](../../DATASET.md)*
