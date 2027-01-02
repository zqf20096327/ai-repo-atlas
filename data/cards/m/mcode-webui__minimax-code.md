# mcode-webui/minimax-code

⭐ 15 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/mcode-webui/minimax-code) · [官网](https://code.minimax.cn/docs/community/webui) · 组织维护 · 中文 README

**浏览器端编码 Agent 工作台：本地运行时执行文件编辑与命令**

MiniMax Code 的 WebUI fork，保留上游 TUI、headless CLI 与 ACP 源码。服务器在本地或自管机器上运行，浏览器连接该服务器；用户选择项目文件夹、描述任务，Agent 执行检查项目、编辑文件、运行命令与测试，用户在同一界面查看会话、文件、diff、终端与预览。模型调用走 MiniMax 账号、官方 API 或自定义 provider（openai-completions/openai-responses/anthropic-messages 格式）。默认绑定 127.0.0.1:2233，支持局域网访问、远程配对、定时任务、插件/Skills/MCP 扩展与 Browser Use。需 Node.js 22.19+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器工作台集成会话、文件、diff、终端与预览面板
- 支持自定义 provider，兼容 openai-completions、openai-responses、anthropic-messages API 格式
- 保留上游 TUI、headless CLI 与 ACP 源码
- 支持插件、Skills、MCP 服务器与 Mini Apps 扩展

## 适用场景

- 让 Agent 定位并修复失败测试，在界面中审查文件改动
- 自托管服务器后从局域网或远程设备访问编码工作区
- 接入自有模型端点与 API key 进行代码任务
- 用定时任务让 Agent 周期性执行工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  Turn a prompt into something that works. Build, review, and keep iterating in your browser—with MiniMax or your own
> L23: **A browser interface with a local runtime.** The server runs on your computer or a machine you manage; the browser
> L117: |**Edit and verify code**|Ask the agent to inspect projects, edit files, run commands and tests, and present chang

## 星数曲线

```mermaid
xychart-beta
    title "mcode-webui/minimax-code 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 8 --> 17
    line [9, 10, 11, 13, 14, 15, 16, 15, 15]
```

2026-12-03 9 → 2027-01-02 15（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ad877eb252a7` · [字段定义](../../DATASET.md)*
