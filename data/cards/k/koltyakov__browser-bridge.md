# koltyakov/browser-bridge

⭐ 33 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/koltyakov/browser-bridge) · [官网](https://bbx.varro.one) · 个人维护

**让编码 agent 检查与操作已打开浏览器标签页的扩展与 CLI**

由浏览器扩展、本地服务和 bbx CLI 组成的工具链：agent 通过 MCP 或 CLI 技能向本地 BBX 服务发请求，服务转交扩展在用户授权共享的标签页内读取页面结构、样式、控制台错误、截图并操作表单。按窗口或标签粒度授权访问，本地运行、无云服务。安装方式包括 Chrome 商店扩展加安装脚本或 npm 全局安装（独立安装器不依赖 Node.js）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扩展+本地服务+CLI 三件套，agent 经 MCP 或 CLI 技能接入
- 读取页面结构、计算样式、控制台错误、截图并操作表单
- 窗口/标签两级授权控制 agent 可访问范围
- 本地默认运行、无云服务

## 适用场景

- 在保持登录态与表单填写的页面上让 agent 调试问题
- 让 agent 沿页面操作流程生成带截图的文档
- 让 agent 对比多个标签页中 API 文档的破坏性变更
- 复现 bug 时让 agent 监控网络请求定位失败请求

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L64: Your agent sends a request through MCP or the CLI. The local BBX service passes it to the browser extension, which 
> L74: BBX supports Claude Code and Claude Desktop, Codex (OpenAI), OpenCode, Cursor / Grok Build, GitHub Copilot, Antigra
> L139: BBX runs locally by default and has no cloud service. If you configure a remote browser, results travel over your 

## 星数曲线

```mermaid
xychart-beta
    title "koltyakov/browser-bridge 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-16", "2026-12-24"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-25 31 → 2026-12-24 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dcc88bef0636` · [字段定义](../../DATASET.md)*
