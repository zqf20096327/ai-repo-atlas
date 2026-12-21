# HamsterKun/Agent-Parliaments

⭐ 19 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/HamsterKun/Agent-Parliaments) · [官网](https://github.com/HamsterKun/Agent-Parliaments/releases/latest) · 个人维护 · 中文 README

**召集本地 AI coding agent 开会辩论、投票达成共识的桌面应用**

基于 Electron 的 Windows 桌面应用，调用本机已安装并登录的 coding agent CLI（Codex、Claude Code、Antigravity、DeepSeek、WorkBuddy、Qoder、ZCode 及 OpenAI 兼容 API），让多个 Agent 背对背独立提案、交叉评审、投票，全票通过后交付；另有代码模式，按规划、实现、自动跑测试、审查真实 diff 的循环改项目文件。提供积木式流程编辑器与内置流程，讨论记录仅存本机。目前仅支持 Windows，也可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 独立提案、交叉评审、可配置表决规则的全票共识流程
- 代码模式下开发者席位直接改文件，应用自动跑测试并对照真实 diff 审查
- 积木式流程编辑器，支持自定义环节提示词与人类拍板节点
- 记录仅存本机，不经过中间服务器；未装的 Agent 可应用内一键安装

## 适用场景

- 让多个模型对同一问题给出经多轮评审的共识答案
- 组建 AI 开发组写代码，自动测试与审查后才交付
- 方案评审时用红蓝攻防流程排查风险，由人类拍板

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **让你电脑上的每个 Agent 一起干活，互相把关**
> L122: |**Google Antigravity**|使用本机的 `agy` 命令行|
> L130: |**自定义 API**|任何兼容 OpenAI 接口的模型服务，填上地址和密钥即可|

## 星数曲线

```mermaid
xychart-beta
    title "HamsterKun/Agent-Parliaments 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4 --> 20
    line [5, 9, 11, 14, 16, 19]
```

2026-12-14 5 → 2026-12-21 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c2e8513315d2` · [字段定义](../../DATASET.md)*
