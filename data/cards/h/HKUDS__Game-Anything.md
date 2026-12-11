# HKUDS/Game-Anything

⭐ 5,008 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**AI 编码助手把学习目标变成可玩浏览器游戏的教育工具**

Game-Anything 提供一套 ga CLI 工具链与 agent API：用户向 AI 编码助手描述学习目标，助手据此生成规则中嵌入知识的浏览器游戏，经 ga verify 的六项检查后可提交至 GameHub 社区目录。另有 AGX 线上环境，让 agent 在同一游戏规则下训练与对战。要求 Node.js 20.10+ 与 Python 3.10+，从源码安装，或通过 install.sh 部署到编码工作区。初始版本含 16 个首发游戏，跨十个学科。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ga CLI 覆盖生成、检查点、验证、打包、发布全流程（ga init/verify/pack/publish）
- ga verify 六项检查：可玩性、新手引导、美术风格、趣味公平、规则保真、可复现训练
- install.sh 一次安装为 9 种编码 agent 各自部署技能副本
- AGX 提供 agent 竞技场与 RL/模仿学习等实践方法

## 适用场景

- 把算法、乐理、法学等概念做成互动小游戏辅助学习
- 让 agent 在游戏规则相同的环境里训练策略
- 向 GameHub 提交并发布自制教育游戏

## 场景标签

`代码生成` `强化学习` · 领域:编码与开发

## 证据(README 行号)

> L145: Game-Anything works inside your AI coding assistant. Quick start lists the supported assistants and how to install
> L79:  Describe your learning goal to your AI coding assistant. With Game-Anything, it turns the goal into a browser game
> L92: Every game is also an environment where AI agents train under the same rules. See AI Practice.

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 93 --> 5454
    line [539, 2593, 5008, 5008]
```

2026-12-07 539 → 2026-12-11 5,008（+4,469）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `1cb6e2b99208` · [字段定义](../../DATASET.md)*
