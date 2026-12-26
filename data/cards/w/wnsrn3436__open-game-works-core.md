# wnsrn3436/open-game-works-core

⭐ 24 · TypeScript · Apache-2.0 · 推送 2026-11-09 · [GitHub](https://github.com/wnsrn3436/open-game-works-core) · 个人维护

**让 AI agent 在预置核心上生成服务器-客户端游戏的 harness**

open-game-works 是一个 harness：基础设施、运营、商店策略、元系统等通用部分预置为 core，AI agent 只编写 gameplay 的 content code。用户在 Claude Code 或 Codex 会话中下发一条命令（如 create game），lead agent 调用各角色 sub-agent，运行编辑-检查-评判循环后汇报。趣味性由盲玩对比旧版本的 judge agents 投票判定，完整性由 bot 试玩、性能剖析、UI 截图等自动化检查判定。状态为开发中，仅在 macOS 上以 Claude Code 测试过，build 命令尚未运行过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条命令触发多 agent 的编辑-检查-评判循环，自动合并到 main 并汇报
- 趣味判定采用多个 judge 盲玩 A/B 对比投票，需三分之二多数才定案
- 证据顺序规则：自动化检查 > bot 遥测 > LLM 意见，未验证项记录为 unknown
- 图片、音乐、音效、语音、3D 模型、精灵动画由本地模型或生成方法产出，缺方法时用占位资源继续循环

## 适用场景

- 用一条命令让 AI agent 从零生成一个服务器-客户端游戏
- 提供参考游戏与玩法视频，让 agent 仿照生成新游戏
- 通过 update game 命令让 agent 按反馈迭代已有游戏

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: open-game-works is a harness in which AI agents make server-client games. The goal is games that reach commercial q
> L25: This repository is the harness: the rules the agents follow, the skills and core module specs they read, the settin
> L83: |`update harness tool: <request>`|Changes `ogw`|

## 星数曲线

```mermaid
xychart-beta
    title "wnsrn3436/open-game-works-core 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-03", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [24, 23, 24, 24]
```

2026-11-27 24 → 2026-12-26 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `7993f1f7b7ac` · [字段定义](../../DATASET.md)*
