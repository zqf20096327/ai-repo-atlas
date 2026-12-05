# andrewngcanton-gif/MCP-SuperAssistant-G

⭐ 225 · TypeScript · GPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) · 个人维护 · 中文 README

**让 Gemini 网页版/AI Studio 连接本地 MCP 工具的 Chrome 扩展**

基于原版 MCP SuperAssistant v0.7.3 的社区增强 Chrome 扩展，在 Gemini 网页版与 Google AI Studio 页面注入侧栏，通过 SSE 连接本地 MCP 服务器（如 WebCodex Proxy），使网页对话中的模型可读取/修改本地项目文件并执行构建测试命令，支持工具调用自动执行、自动插入与自动发送的多轮闭环。相比原版修复自动发送卡住、历史对话重复回放等问题，新增 RTK 输出压缩开关。通过 GitHub Releases 预构建包加载或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Gemini/AI Studio 网页注入 MCP 工具调用侧栏，支持自动执行/插入/发送三开关闭环
- 连接本地 MCP 服务（WebCodex），模型可读改本地代码并运行命令
- RTK 开关压缩长输出，兼容 WebCodex v0.5.0/v0.5.1
- 修复原版多工具并发合批、自动发送卡住与历史误回放问题

## 适用场景

- 用 Gemini 网页版对话直接操作本地代码项目
- 在 AI Studio 里自动跑构建测试并回传结果迭代
- 通过 RTK 压缩工具输出节省 token

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **MCP SuperAssistant G** 是一款社区增强版 Chrome 扩展（基于 原版 MCP SuperAssistant v0.7.3），**让 Gemini 网页版与 Google AI Studio 也能像 AI
> L9: 相比原版，本项目重点修复了多工具并发合批、自动发送卡住与历史对话误回放等高频断点，大幅精简了省 token 的工具说明，并针对 WebCodex 与 RTK 输出压缩做了开箱适配。你可以直接下载 GitHub Releases 中的
> L87: 网页 AI（Gemini / AI Studio） ←→ 本浏览器扩展 ←→ 本地 Proxy（SSE） ←→ WebCodex（本地项目）

## 星数曲线

```mermaid
xychart-beta
    title "andrewngcanton-gif/MCP-SuperAssistant-G 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 120 --> 234
    line [129, 157, 210, 225]
```

2026-12-02 129 → 2026-12-05 225（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `d5fcca8ef0ae` · [字段定义](../../DATASET.md)*
