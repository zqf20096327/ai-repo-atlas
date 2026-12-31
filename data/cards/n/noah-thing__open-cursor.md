# noah-thing/open-cursor

⭐ 91 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/noah-thing/open-cursor) · [官网](https://opencursor.org) · 个人维护

**用自有 API key 或本地模型运行的开源 AI 代码编辑器**

基于 Code - OSS 的分支，内置 Agent、Tab 补全与 Cmd+K 内联编辑，界面布局沿用 Cursor 习惯，兼容 VS Code 扩展、主题与设置。特点在于模型接入方式：可指向自己的 API key、本机模型，或后台调用已登录的 Claude Code、Codex、Grok、Antigravity CLI 订阅，请求从本机直达提供商，无账号、无中间代理。提供 macOS/Windows/Linux 安装包与安装脚本，可从源码构建（需 Node 24），支持 WSL 远程连接。构建未签名，首次启动需额外放行。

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

- Agent 四种模式（Agent/Plan/Debug/Ask）与分级自主权限、检查点恢复
- Tab 补全支持 Codestral、Ollama 等本地 fill-in-middle 模型
- 四种模型来源：免费模型、CLI 订阅、本地服务器、API key，密钥存于系统钥匙串
- 本地代码库索引支持语义搜索，可配置 OpenAI/Gemini/Ollama/LM Studio/vLLM 等嵌入后端

## 适用场景

- 不想通过中间服务器、用自己的 API key 或订阅使用 AI 代码编辑
- 在本地或局域网运行模型做代码补全与 Agent 编辑
- 迁移 Cursor 项目并复用现有 rules、skills 与 MCP 配置
- 在 Windows 上通过 WSL 对 Linux 文件运行 Agent 与 CLI 工具

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L26: OpenCursor is a fork of Code - OSS with an agent, Tab completion and inline editing built in. It is laid out the wa
> L28: What sets it apart is who you pay. Point it at an API key, a model running on your machine, or the Claude Code, Cod

## 星数曲线

```mermaid
xychart-beta
    title "noah-thing/open-cursor 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 66 --> 93
    line [68, 69, 70, 73, 74, 75, 77, 81, 83, 84, 86, 87, 89, 88, 89, 90, 91, 91]
```

2026-12-02 68 → 2026-12-31 91（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `df6f090ab6b2` · [字段定义](../../DATASET.md)*
