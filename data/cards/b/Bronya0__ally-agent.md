# Bronya0/ally-agent

⭐ 153 · Go · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**本地项目的桌面 AI 编程助手：对话改代码、跑命令、SSH 远程开发**

使用 Go 与 MyGo 构建的原生桌面 AI 编程助手，覆盖 Windows/macOS/Linux。通过对话读取、搜索、编辑项目文件与运行命令，写入受工作区边界、文本匹配和原子写入保护；授权 SSH 节点后可读写远程文件并批量传输。支持多工作区与并行子代理、MCP（stdio/SSE/Streamable HTTP）、Skills 自动发现、JS/TS zip 插件系统、无头运行与本地 HTTP API。模型侧支持 OpenAI/Anthropic 协议及兼容服务、多 API Key 故障转移，并通过稳定前缀复用实现 prompt 缓存。发行包内置 ripgrep 与 fd。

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

- 对话式读写项目文件与执行命令，内置 ripgrep 和 fd
- SSH 远程开发：读写远程文件、执行命令、批量传文件
- MCP（stdio/SSE/Streamable HTTP）与 Skills 自动发现
- JS/TS zip 插件系统与 --headless 无头运行、本地 HTTP API

## 适用场景

- 在自己的项目目录里通过对话理解代码并完成修改
- 通过 SSH 授权把任务交给远程主机执行
- 用并行子代理处理复杂的多步骤开发任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L40: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 146 --> 157
    line [147, 149, 153, 154, 155, 156, 155, 154, 153]
```

2026-11-19 147 → 2026-12-18 153（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `dc9c0316a6c1` · [字段定义](../../DATASET.md)*
