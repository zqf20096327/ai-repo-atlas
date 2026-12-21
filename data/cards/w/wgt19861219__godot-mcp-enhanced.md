# wgt19861219/godot-mcp-enhanced

⭐ 108 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/wgt19861219/godot-mcp-enhanced) · [官网](https://godotengine.org/asset-library/asset?user=wgt19861219) · 个人维护 · 中文 README

**给 MCP 客户端提供 Godot 项目读写运行验证的工具层**

面向 Godot 4.5–4.8 的 MCP 服务器，通过 46 个工具（279 个 action）让 AI 客户端读取、编辑、运行并验证 Godot 项目。采用 headless CLI + 编辑器 WebSocket + 游戏 TCP bridge 三层架构，编辑器写操作接入原生 undo 栈，游戏 bridge 提供运行时状态读取、截图、输入模拟与录制回放。内置路径白名单、GDScript 注入扫描、确认令牌等防护，并披露沙箱可被间接绕过的边界；提供 npm 命令行负责 Godot 安装、模板初始化、GIF 录制与 Web 导出。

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

- 三层架构：headless CLI / 编辑器 WebSocket / 游戏 TCP bridge
- 确定性 playtest：playtest.seed RNG 锁定 + fixed_delta + snapshot/restore
- 安全体系：路径白名单、注入防御、确认令牌、输出防伪
- 内置可玩模板与 game-wizard 一条龙向导 skill

## 适用场景

- 用 Claude Code 等客户端从一句话需求生成并验证 Godot 游戏
- AI 改完脚本后自动跑结构化测试套件做交付门禁
- 对运行中的游戏做输入模拟与逐帧确定性验证
- 把游玩过程录成 GIF 或导出网页版分享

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
    x-axis ["2026-11-22", "2026-11-26", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-21"]
    y-axis "stars" 105 --> 110
    line [106, 107, 108, 109, 108, 108]
```

2026-11-22 106 → 2026-12-21 108（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `caaf3f4b4745` · [字段定义](../../DATASET.md)*
