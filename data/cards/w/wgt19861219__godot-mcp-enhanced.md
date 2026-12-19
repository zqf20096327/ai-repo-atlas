# wgt19861219/godot-mcp-enhanced

⭐ 108 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/wgt19861219/godot-mcp-enhanced) · [官网](https://godotengine.org/asset-library/asset?user=wgt19861219) · 个人维护 · 中文 README

**给 AI 客户端提供读写运行验证 Godot 项目的 MCP 工具层**

面向 Godot 4.5-4.7 的 MCP server，通过 46 个工具（279 个 action）覆盖场景/脚本/UI/动画/物理/音频/测试/导出等操作，接入 Claude Code、Cursor 等 15 个 MCP 客户端。采用 headless + editor + game bridge 三层架构，后者经 TCP 连接运行中的游戏做运行时状态读取、输入模拟与 frame-verify。内置路径白名单、注入防御、sandbox、确认令牌等安全机制，qa 套件支持 RNG 锁定的确定性 playtest。经 npm 分发，本地运行。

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

- 三层架构：headless CLI / Editor WebSocket / Game Bridge（TCP 连运行中游戏）
- 确定性 playtest：playtest.seed RNG 锁定 + fixed_delta + snapshot/restore
- 安全体系：路径白名单 deny-by-default、GDScript 注入防御、危险操作确认令牌
- editor 层写操作注册进 Godot 原生 undo 栈，可 Ctrl+Z 回退

## 适用场景

- 用自然语言让 AI 建项目、写脚本并跑通验证，不打开 Godot 编辑器
- 对 AI 生成的游戏跑确定性回归测试与交付门禁检查
- 录制游玩过程生成 demo GIF 或导出网页版试玩链接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: 给 AI(Claude Code、Cursor、CodeBuddy 等 MCP 客户端)一个能真正读、写、跑、验证 Godot 项目的
> L7: 工具层:46 个 MCP 工具(merged,共 279 个 action;完整清单见 capability-matrix)覆盖场景/脚本/UI/动画/物理/粒子/导航/音频/测试/导出/3D 参数化资产(asset:11 shap
> L75: **下一步:接入 AI 客户端** — 上面所有能力都经 MCP 提供给 AI 使用。先到 **快速开始** 用一分钟完成配置(Claude Code / Cursor / ZCode / CodeBuddy 等 15 个客户端)

## 星数曲线

```mermaid
xychart-beta
    title "wgt19861219/godot-mcp-enhanced 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 104 --> 110
    line [105, 106, 107, 108, 109, 108, 108]
```

2026-11-20 105 → 2026-12-19 108（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c086e95747e0` · [字段定义](../../DATASET.md)*
