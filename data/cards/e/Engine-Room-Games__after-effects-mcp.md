# Engine-Room-Games/after-effects-mcp

⭐ 57 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Engine-Room-Games/after-effects-mcp) · [官网](https://www.npmjs.com/package/@engine-room/after-effects-mcp) · 组织维护

**通过 MCP 让 AI 助手操作 After Effects 生成动画**

一个 MCP 服务器，连接本机运行的 After Effects 与支持 MCP 的 AI 应用：用户以自然语言描述动画，工具读取合成、创建图层、关键帧、缓动、效果、表达式和文本，且生成的都是普通 AE 元素，可继续手工编辑。安装方式包括 Claude Desktop 的 .mcpb、Claude Code 插件、各应用 MCP 配置或独立可执行文件；工具侧需 Node 22 或以上（npx 方式）。含 89 个工具，支持风格指南学习、Premiere 模板导出、后台渲染，面板仅监听 127.0.0.1 且需密钥验证，提供只读模式和禁用脚本开关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 89 个工具覆盖图层、关键帧、效果、表达式与渲染
- 从现有合成读取颜色、字体与节奏生成 house-style.md 风格指南
- 支持只读模式与关闭 run_jsx 脚本执行的安全开关
- 面板仅监听 127.0.0.1 并要求每次启动新生成的密钥

## 适用场景

- 用自然语言让 AI 帮我做 lower third、KPI 动画等动效
- 把团队既有合成提炼成风格指南，后续动画统一风格
- 导出 Motion Graphics 模板给 Premiere 使用
- 批量渲染合成到 renders 文件夹

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: # After Effects MCP
> L53: - **An AI app that runs tools on your own computer.** The tools talk to After Effects directly on your machine, so 

## 星数曲线

```mermaid
xychart-beta
    title "Engine-Room-Games/after-effects-mcp 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-11-30"]
    y-axis "stars" 33 --> 59
    line [37, 38, 40, 41, 35, 49, 51, 52, 53, 54, 55, 56, 57, 57]
```

2026-10-28 37 → 2026-11-30 57（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `6af3f5c68ff6` · [字段定义](../../DATASET.md)*
