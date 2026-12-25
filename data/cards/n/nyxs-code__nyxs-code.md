# nyxs-code/nyxs-code

⭐ 11 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nyxs-code/nyxs-code) · [官网](https://nyxs.dev) · 个人维护

**在本地机器上与开发者协作编码的桌面 AI Agent**

基于 Rust/Tauri 的桌面编码代理应用，将聊天、终端、浏览器、文件树与 diff 审查整合在一个窗口中。支持 20+ API 提供商、6 个 agent CLI 与任意 OpenAI 兼容端点；所有改动记录在 shadow git 仓库中，可回退到任意消息。提供权限模式、MCP/skills/plugins 扩展、SSH 远程、定时任务、headless 脚本模式，覆盖 Windows/macOS/Linux，需 Google 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改动全部记录于 shadow git，可回退代码、对话或两者
- 内置浏览器可导航、点击、填表与截图，支持computer use操作桌面
- 20+ API 提供商、6 个 agent CLI 及任意 OpenAI 兼容端点
- 支持 MCP 服务器、skills、plugins、自定义命令与 hooks 扩展

## 适用场景

- 在本地项目中让 AI 代理读写文件、跑终端命令并审查 diff
- 在统一界面里使用已有的 Claude Code/Codex 等订阅
- 定时运行例行任务或用 headless 模式批量执行脚本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The coding agent that works on your machine.
> L25:  Works with the models and agents you already pay for: Claude Code, Codex, Cursor, Gemini, Grok, DeepSeek, Mistral,
> L37: - **Safe to let loose.** Every change is tracked in a shadow git repository, so you can rewind

## 星数曲线

```mermaid
xychart-beta
    title "nyxs-code/nyxs-code 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-18 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `42c26ffb37c5` · [字段定义](../../DATASET.md)*
