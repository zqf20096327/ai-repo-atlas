# wgt19861219/godot-mcp-enhanced

⭐ 108 · TypeScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/wgt19861219/godot-mcp-enhanced) · [官网](https://godotengine.org/asset-library/asset?user=wgt19861219) · 个人维护 · 中文 README

**给 AI 客户端读写运行验证 Godot 项目的 MCP 工具层**

面向 Godot 4.5–4.8 的 MCP server，通过 headless CLI、editor WebSocket、game bridge 三层连接覆盖场景/脚本/动画/物理/测试/导出等操作，46 个工具共 279 个 action。核心机制包括 GDScript 注入防御、路径白名单、确认令牌等安全层，以及 run_and_verify、qa 断言、playtest.seed 随机锁定构成的改→跑→验证闭环。以 npm 包分发，支持 15 个 MCP 客户端接入；README 声明沙箱可被间接绕过，仅限本地可信环境。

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

- 三层架构：headless CLI / editor WebSocket / game bridge（TCP 连运行中游戏）
- 确定性 playtest：RNG 锁定、fixed_delta、step_until、snapshot/restore
- 安全层：路径白名单、GDScript 注入防御、确认令牌、输出防伪
- npx 一条命令安装 Godot、生成可玩模板、录制 GIF、导出网页版

## 适用场景

- 用一句话让 AI 生成并跑通一个 Godot 小游戏
- 对 AI 写的游戏跑确定性自动化测试与交付门禁
- 录制游戏演示 GIF 或导出网页版分享试玩

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: 给 AI(Claude Code、Cursor、CodeBuddy 等 MCP 客户端)一个能真正读、写、跑、验证 Godot 项目的
> L8: (headless + editor + game bridge)+ 路径白名单 / 注入防御 / sandbox 安全体系。
> L75: **下一步:接入 AI 客户端** — 上面所有能力都经 MCP 提供给 AI 使用。先到 **快速开始** 用一分钟完成配置(Claude Code / Cursor / ZCode / CodeBuddy 等 15 个客户端)

## 星数曲线

```mermaid
xychart-beta
    title "wgt19861219/godot-mcp-enhanced 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 105 --> 110
    line [106, 107, 108, 109, 108, 108]
```

2026-11-21 106 → 2026-12-20 108（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `045ae1013bc7` · [字段定义](../../DATASET.md)*
