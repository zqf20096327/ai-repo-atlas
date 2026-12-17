# luisg0nc/molda

⭐ 4 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/luisg0nc/molda) · [官网](https://molda.luisg.me) · 个人维护

**让 Claude Code 智能体建造 CAD 零件与电路板的 Linux 桌面工作台**

MOLDA 是一个桌面工作台，将 Claude Code 作为命令行程序运行在自有聊天界面之后，并通过 MCP 服务器向其提供工具。项目由条目组成，每次保存即构建并由工具包生成 3D 模型或电路板；条目间的链接需求会在每次构建后重新检查。功能来自可加载的工具包，内置 torno（build123d 零件）、pino（KiCad 电路板）、limite（CalculiX 强度校核）、tunel（OpenFOAM 流场研究）四个，用户也可按 @molda/sdk 编写自己的工具包。要求已安装并登录 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 服务器向 Claude Code 提供工具，保存即构建并渲染
- 内置 CAD（build123d）、电路板（KiCad）、强度（CalculiX）、流场（OpenFOAM）四个工具包
- 点击选择或 Pin 标注作为上下文传入提示词，条目链接需求自动复检
- 提供 @molda/sdk（1.0，semver）供编写自定义工具包

## 适用场景

- 在同一个项目里做打印外壳、内部电路板和结构件强度校核
- 用对话加点选的方式让智能体修改零件模型
- 为自己的领域编写工具包接入工作台

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A desktop workbench where an AI coding agent builds things with toolkits.
> L31: MOLDA is a desktop workbench where an AI coding agent, Claude Code, builds things with toolkits. You open a
> L143: MOLDA runs Claude Code as a command-line program behind a chat of its own, and gives it tools through an MCP serve

## 星数曲线

```mermaid
xychart-beta
    title "luisg0nc/molda 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-17 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 low · 依据 README sha `dc6358a374ac` · [字段定义](../../DATASET.md)*
