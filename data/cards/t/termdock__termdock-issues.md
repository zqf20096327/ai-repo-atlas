# termdock/termdock-issues

⭐ 161 · Shell · 推送 2026-12-23 · [GitHub](https://github.com/termdock/termdock-issues) · [官网](https://termdock.com) · 组织维护 · 中文 README

**多 AI CLI 终端桌面应用：并行管理各 agent 并远程接入**

面向开发者与 AI CLI 用户的桌面终端应用（macOS/Windows），在窗口内并行运行 Claude Code、Codex、Antigravity CLI、OpenCode、GitLab Duo 等命令行 agent，支持 agent 间任务移交、WebGL 终端渲染、会话持久化与远程工作区（LAN/SSH）、手机浏览器接入。自带基于 Tree-sitter+LSP 的 Code Graph 与 MCP server 用于检查 agent 改动，并包含 Git diff 审查、AST 代码索引与语音输入。AI CLI 的账号与订阅需用户自备。应用闭源，本仓库用于发布与 issue。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 并行运行多个 AI agent 并支持任务移交与审查协作
- 本地/对端终端后台持久运行，手机浏览器与 Telegram/Discord 远程访问
- Tree-sitter+LSP 代码图与 MCP server，diff 影响分析
- WebGL GPU 渲染终端与自定义主题/字体/背景

## 适用场景

- 在一个窗口中同时运行并协调多个 AI 编程 agent
- 在手机上查看和输入指令控制电脑上的终端
- 提交前用代码图检查 agent 修改的影响范围
- 跨多台机器挂载工作区并统一管理终端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L32: Termdock combines a terminal emulator, AI agent sessions, remote workspaces, and Git review in one desktop app. Use
> L100: ### Run Claude Code, Codex, and Other AI Agents
> L102: Run supported agents such as **Claude Code, Codex, Antigravity CLI (agy), OpenCode, and GitLab Duo** in managed te

## 星数曲线

```mermaid
xychart-beta
    title "termdock/termdock-issues 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-07", "2026-12-25"]
    y-axis "stars" 159 --> 162
    line [160, 161, 161]
```

2026-11-26 160 → 2026-12-25 161（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `baa79aa95ec4` · [字段定义](../../DATASET.md)*
