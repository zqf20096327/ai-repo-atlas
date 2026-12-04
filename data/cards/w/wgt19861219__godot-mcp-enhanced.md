# wgt19861219/godot-mcp-enhanced

⭐ 108 · TypeScript · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/wgt19861219/godot-mcp-enhanced) · [官网](https://godotengine.org/asset-library/asset?user=wgt19861219) · 个人维护 · 中文 README

**给 Godot 开发者的 MCP 工具层：让 AI 读写运行并验证游戏项目**

面向 Godot 4.5–4.7 的 MCP server，通过 npx 提供命令行与 46 个工具（279 个 action），覆盖场景/脚本/UI/动画/物理/粒子/导航/音频/测试/导出等操作。三层架构：headless CLI、editor WebSocket、game bridge（TCP 连接运行中的游戏，读取运行时状态、输入模拟、录制回放与 frame-verify）。内置路径白名单、注入防御、sandbox、确认令牌等安全机制，以及 qa 确定性 playtest（playtest.seed RNG 锁定）与可玩模板、GIF 录制、网页导出等功能。仅限本地可信环境，不提供远程认证或加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个 MCP 工具 / 279 个 action，覆盖场景、脚本、测试、导出等操作
- 三层架构：headless CLI + editor WebSocket + game bridge 运行时控制
- qa 确定性 playtest：playtest.seed RNG 锁定 + fixed_delta + step_until
- 安全体系：路径白名单、GDScript 注入防御、确认令牌、输出防伪

## 适用场景

- 用 Claude Code / Cursor 等 MCP 客户端生成并迭代 Godot 游戏项目
- 对 AI 写的游戏跑确定性 playtest 与交付门禁验证
- 录制游玩过程为 GIF demo 或导出网页版试玩

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: 给 AI(Claude Code、Cursor、CodeBuddy 等 MCP 客户端)一个能真正读、写、跑、验证 Godot 项目的
> L8: (headless + editor + game bridge)+ 路径白名单 / 注入防御 / sandbox 安全体系。
> L9: 赛道竞品普遍押注「生成」(authoring),本项目押注「验证」(verification)——QA 编排、回归 diff、操作审计与确定性 playtest 共同构成 **AI 游戏开发的持续验证管线**(CI for AI-a

## 星数曲线

```mermaid
xychart-beta
    title "wgt19861219/godot-mcp-enhanced 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 102 --> 109
    line [103, 104, 105, 106, 107, 108, 108]
```

2026-11-01 103 → 2026-12-04 108（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `b25a49a13885` · [字段定义](../../DATASET.md)*
