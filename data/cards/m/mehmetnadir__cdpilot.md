# mehmetnadir/cdpilot

⭐ 34 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/mehmetnadir/cdpilot) · [官网](https://cdpilot.ndr.ist) · 个人维护

**终端里的纯 CDP 浏览器自动化 CLI，附带 MCP 服务器供 AI 编码代理使用**

基于 Chrome DevTools Protocol 的浏览器自动化命令行工具，不依赖 Puppeteer/Playwright/Selenium，npm 零依赖（Python 侧仅需 websockets，由向导自动安装）。提供 70+ 命令覆盖导航、点击、输入、截图、网络、控制台、可访问性、视频理解与反爬对策，支持按可见文本定位和测试断言。面向 AI 代理与开发者：内置 MCP 服务器（50 个工具，可裁剪至 10 个核心工具），可通过 Claude Code 插件市场一键安装，并对 MCP 工具的 URL 打开、浏览器连接、环境变量读取等设置默认拒绝、需显式 opt-in 的安全边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 70+ 命令，零 npm 依赖，纯 CDP over HTTP/WebSocket
- 内置 MCP 服务器，支持 --tools core 精简工具列表（11 工具 ≈1,076 tokens）
- MCP 会话保存的 flow 带 written_by 标记，CLI 覆盖需 --trust-flow
- 自动选择浏览器（扩展工作负载选 Vivaldi/Brave，纯自动化选 Chrome）并可安装 Chrome for Testing

## 适用场景

- 让 Claude Code 等 AI 编码代理安全地操作浏览器完成任务
- 无 LLM 的命令行端到端测试与页面断言
- 为浏览器扩展开发加载未打包扩展
- 多项目并行的隔离浏览器会话自动化

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > Zero-npm-dependency browser automation from your terminal. One command, full control.
> L29: - **Zero npm dependencies** — No Puppeteer, no Playwright, no Selenium. Pure CDP over HTTP/WebSocket; the Python si
> L31: - **AI-agent friendly** — Designed for Claude, GPT, Gemini, and any LLM tool-use workflow

## 星数曲线

```mermaid
xychart-beta
    title "mehmetnadir/cdpilot 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-21", "2026-12-08"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-08 33 → 2026-12-08 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `7ada1345644a` · [字段定义](../../DATASET.md)*
