# mifsopo1/MifBlender

⭐ 440 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/mifsopo1/MifBlender) · [官网](https://mifshowcase.store/mifblender) · 个人维护

**让 AI 助手在运行中的 Blender 内执行 765 种类型化工具的 MCP 服务器**

MifBlender 由一个 MCP 服务器和一个 Blender 插件组成，让 Claude Code、Claude Desktop、Cursor 等 MCP 客户端在正在运行的 Blender 中执行建模、材质与 UV、绑骨与动画、模拟、渲染与合成及网格质量检查等 765 个工具。每个调用在运行前校验参数、运行后回读场景结果，一次调用对应一步撤销；默认精简模式只加载三个工具，其余按需发现。全部本地运行，监听 127.0.0.1 并用 token 校验。支持无窗口 headless 运行与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 765 个类型化工具覆盖建模、材质、绑骨、动画、模拟与渲染
- 调用前参数校验、调用后回读场景，一次调用一步撤销
- lean 默认模式按需发现工具，可配置加载 33 个工具包
- 支持 headless/CI 运行、systemd 服务与 Docker 示例

## 适用场景

- 用对话式 AI 在 Blender 中建模、渲染并生成预览
- 把游戏资产优化为 game-ready（减面、烘焙贴图）
- 在服务器或 CI 上无窗口批量运行 Blender 任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L42: **MifBlender lets your AI assistant work inside a running Blender**, through 765 typed, checked tools. Free for any
> L160: **Claude Code:** `claude mcp add --scope user mifblender -- uvx mifblender-mcp`, then check with `claude mcp list`
> L176: **Anything else:** `setup` also knows Windsurf, VS Code and Codex. For other MCP clients, run `uvx mifblender-mcp`

## 星数曲线

```mermaid
xychart-beta
    title "mifsopo1/MifBlender 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 483
    line [3, 135, 288, 321, 332, 345, 358, 365, 369, 375, 380, 385, 387, 394, 396, 397, 404, 410, 415, 422, 434, 436, 440, 440]
```

2026-12-04 3 → 2027-01-02 440（+437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `ab9a10c6114a` · [字段定义](../../DATASET.md)*
