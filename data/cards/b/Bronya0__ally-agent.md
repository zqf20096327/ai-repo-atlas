# Bronya0/ally-agent

⭐ 153 · Go · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**轻量原生桌面 AI 编程助手，对话中理解项目并改代码**

用 Go 与 MyGo 构建的跨平台桌面应用，通过对话读取、搜索、编辑项目文件并执行命令；支持授权 SSH 节点后进行远程读写与文件传输，多工作区与并行子代理并行开发。工具层写入受工作区边界、文本匹配与原子写入保护，发行包内置 ripgrep 与 fd。模型接入走 OpenAI Chat Completions/Responses、Anthropic Messages 及兼容服务，或 ChatGPT 登录；支持 MCP（stdio/SSE/Streamable HTTP）、JS/TS 插件系统、本地 HTTP API 与无头运行。提供 Windows/macOS/Linux 安装包，构建需 Go 1.27.3 与 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多工作区并行开发与并行子代理，主代理兜底子代理决策
- 原生支持 SSH 远程开发，本机与远端批量传文件
- MCP 三种传输协议与 JS/TS zip 插件系统
- 本地 HTTP API 与 --headless 无头运行，定时任务持久化

## 适用场景

- 在对话中让 AI 理解并修改本地项目代码
- 授权 SSH 节点后在远程主机上执行开发任务
- 通过 MCP 与插件扩展 AI 助手的工具能力
- 服务器上无桌面环境时以无头模式调用本地 API

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L40: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 148 --> 157
    line [149, 153, 154, 155, 156, 155, 154, 153, 153]
```

2026-11-21 149 → 2026-12-20 153（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e19322f4cf54` · [字段定义](../../DATASET.md)*
