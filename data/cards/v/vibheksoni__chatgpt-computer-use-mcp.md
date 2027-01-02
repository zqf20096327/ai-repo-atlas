# vibheksoni/chatgpt-computer-use-mcp

⭐ 4 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/vibheksoni/chatgpt-computer-use-mcp) · 个人维护

**本地 MCP 服务器+JS SDK：让任意 AI agent 操作 Windows 桌面**

把 OpenAI ChatGPT 桌面应用内置的 computer use 引擎封装为本地 MCP 服务器与 JavaScript SDK，供 Claude、Cursor、Codex、VS Code 等客户端或自写脚本调用。工具集覆盖窗口/应用枚举、截图捕获、点击、输入、按键、滚动、拖拽、录音频等；支持环境变量限定可用应用范围。首次运行从 OpenAI 公开下载包中提取带签名的引擎文件并每日检查更新。仅支持 Windows x64，非官方、依赖 OpenAI 条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 13 个 MCP 工具：截图、点击、输入、拖拽、录音频等
- 支持 `look: true` 在同一次调用返回新截图
- CUA_APPS 白名单限定 agent 可见应用范围
- 从 OpenAI 下载包提取引擎文件并验证签名，每日自动更新

## 适用场景

- 让 Claude Code/Cursor 等 agent 代为操作 Windows 应用
- 用 JavaScript SDK 编写桌面自动化脚本
- 以白名单方式限定 agent 只能操作指定应用

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: A local MCP server and a small JavaScript SDK for the computer use engine OpenAI ships in the ChatGPT desktop app.
> L6: Claude, Cursor, Codex, VS Code or your own script can see a window, click, type, drag and scroll.

## 星数曲线

```mermaid
xychart-beta
    title "vibheksoni/chatgpt-computer-use-mcp 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2cfc259bed84` · [字段定义](../../DATASET.md)*
