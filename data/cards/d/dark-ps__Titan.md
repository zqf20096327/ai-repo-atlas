# dark-ps/Titan

⭐ 35 · JavaScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/dark-ps/Titan) · [官网](https://dark.ps) · 组织维护

**浏览器端自主 AI 代理工作台：在本地工作区执行文件与工具任务**

Titan 是 Ps Agent 终端代系的 Web 演进版，以 Python 本地服务加浏览器界面运行。用户配置模型供应商或本地模型后，通过聊天驱动代理读写项目工作区文件、搜索网页、经 Playwright 操作浏览器、调用 MCP 服务器与可编辑的 Python 工具/技能。支持流式输出、逐聊天审批控制、Time Machine 快照、加密导出、长期 Memory（上限 200 条）与 PC/移动/TV 自适应界面。前端已编译打包，仅重建前端或 npx 类 MCP 时需要 Node.js；实际可用工具取决于所选模型的工具调用支持与已装依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天驱动的代理：文件读写、代码分析、网页搜索与 Playwright 浏览器操作
- 模型连接内置预设，含 OpenAI 兼容、Anthropic Messages API、Ollama、LM Studio 与自定义端点
- 本地 GGUF 模型目录与下载管理
- MCP 服务器管理、可编辑技能/工具与逐聊天审批控制

## 适用场景

- 让代理在指定项目工作区里探索代码并提出/执行修改
- 通过自建 MCP 服务器扩展代理工具能力
- 在本地下载 GGUF 模型离线驱动代理任务
- 对代理的每步操作做审批与工作区快照回滚

## 场景标签

`浏览器自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A browser-based autonomous AI agent and project workspace**
> L28: Titan is a Python application with a local web server and a browser-based user interface. You open it in a desktop 
> L42: |Model connections|Built-in model entries, OpenAI-compatible providers, Anthropic Messages API providers, Ollama, L

## 星数曲线

```mermaid
xychart-beta
    title "dark-ps/Titan 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-27", "2027-01-02"]
    y-axis "stars" 21 --> 36
    line [22, 24, 28, 29, 30, 31, 33, 34, 35, 35]
```

2026-12-07 22 → 2027-01-02 35（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `05b864a2ced0` · [字段定义](../../DATASET.md)*
