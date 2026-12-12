# HKUDS/Game-Anything

⭐ 5,950 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/HKUDS/Game-Anything) · [官网](https://agx.cool) · 组织维护 · 中文 README

**把学习主题交给 AI 编码助手生成浏览器教育游戏**

Game-Anything 提供一套安装到 AI 编码助手中的技能与 ga 命令行工具：用户用一句话描述想学的知识，助手经澄清需求、模板初始化、灰盒试玩、两三轮修订后生成规则中嵌入知识点的浏览器游戏。ga verify 执行六项检查（可运行、新手引导、视觉、规则保真、agent 支持、难度公平），ga spec-check 校验需求与知识声明。生成游戏托管在 GameHub 社区目录；同一游戏还可作为 AGX 平台上 agent 对战与训练的环境。支持 Windows，需 Node.js 20.10+ 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话学习目标经澄清-模板-修订-验证流程生成浏览器游戏
- ga verify 六项自动检查含规则保真与 agent 支持项
- 游戏可双用途：玩家在 GameHub 游玩，agent 在 AGX 竞技场对局
- 资源生成 provider 可插拔，支持自定义 Meshy 等外部服务

## 适用场景

- 把算法、乐理、法律等概念做成可交互的教学游戏
- 在 GameHub 浏览并游玩社区已发布的游戏
- 为自己的 agent 搭建规则明确的训练/对战环境
- 参与生成-试玩-提 PR 的社区游戏共建流程

## 场景标签

`强化学习` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L82:  Describe your learning goal to your AI coding assistant. With Game-Anything, it turns the goal into a browser game
> L148: Game-Anything works inside your AI coding assistant. Quick start lists the supported assistants and how to install
> L152: A request like this became **Big-O Warehouse**. To play it, install the dependencies and run `node harness/cli/ga.

## 星数曲线

```mermaid
xychart-beta
    title "HKUDS/Game-Anything 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 0 --> 6491
    line [539, 2593, 5008, 5950]
```

2026-12-07 539 → 2026-12-12 5,950（+5,411）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `b21567aded13` · [字段定义](../../DATASET.md)*
