# kwilcz/graphally

⭐ 30 · JavaScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/kwilcz/graphally) · 个人维护

**让 AI agent 生成可编辑 SVG 技术图的技能与引擎**

graphally 是一个 agent skill 加渲染引擎：agent 以 HTML（部件与嵌套）+ CSS（布局）+ JSON（连接列表）写出图源，引擎在浏览器中排版、绕开盒子布线、放置标签，输出明暗两套主题的 SVG 与 PNG。支持架构、网络、层级、BPMN、流程图、时间计划、时序图、Terraform 仓库起草等图型，共用浏览器这一套布局引擎。仅 agent 所在机器需要 Node.js 18+ 与 Chrome/Chromium/Edge，读图者无需安装任何东西，提供 Claude Code、GitHub CLI、Copilot CLI、skills CLI 等多种安装途径，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 八类图共用浏览器布局引擎，无需各图型独立布局器
- 输出明暗双主题的 SVG 与 PNG，HTML 源可在浏览器直接查看编辑
- 提供 terraform-diagram 从 Terraform 代码起草图
- 安装仅覆盖 agent 机器，读图端零依赖

## 适用场景

- 让 agent 画出某个服务的架构图或 ./infra 里的 Terraform 图
- 为团队文档生成带公司字体与图标风格的图表
- 把结算流程画成 BPMN 或时序图

## 场景标签

 · 领域:开发工具/图表生成

## 证据(README 行号)

> L5: graphally is an agent skill and the engine behind it. The agent writes a diagram as a small page: HTML for the parts
> L55: The skill needs **Node.js 18 or later** and **Chrome, Chromium or Edge** on the machine where the agent runs. There
> L101: Ask your agent as you would ask a colleague: "draw the architecture of this service", "diagram the Terraform in ./

## 星数曲线

```mermaid
xychart-beta
    title "kwilcz/graphally 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 23 --> 31
    line [24, 25, 26, 27, 30, 30]
```

2026-11-20 24 → 2026-12-19 30（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `01014d419801` · [字段定义](../../DATASET.md)*
