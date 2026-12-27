# Bronya0/ally-agent

⭐ 159 · Go · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**本地项目的轻量原生桌面 AI 编程助手**

使用 Go 与 MyGo 构建的跨平台桌面编程助手，覆盖 Windows、macOS 与 Linux。通过对话读写项目文件、搜索工作区、执行命令与管理任务，写入受工作区边界、文本匹配和原子写入保护；支持授权 SSH 节点做远程开发、多工作区与并行子代理。模型接入采用 OpenAI/Anthropic 协议及兼容服务，支持多 API Key 故障转移与 prompt 缓存；提供 MCP、Skills、JS/TS 插件系统和本地 HTTP API 与无头运行模式。发行包内置 ripgrep 与 fd，无需额外安装。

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

- SSH 远程开发：读写远程文件、执行命令与批量传输文件
- 多工作区并行开发与并行子代理，可单独停止
- MCP（stdio/SSE/Streamable HTTP）与 Skills 按需加载
- 本地 HTTP API 与 --headless 无头运行，供脚本与自动化调用

## 适用场景

- 在对话中让 AI 理解并修改本地项目代码
- 通过 SSH 节点把开发任务交给远程主机执行
- 同时管理多个项目工作区和并行子代理任务
- 用无头模式与 HTTP API 把 Ally 接入自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L42: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。
> L56: - 提供本地 HTTP API，供插件、脚本、IDE 与自动化工具调用，首次集成见 API 最小接入实践；同一程序支持 `--headless` 无头运行，服务器无需桌面环境，API 自动开启，`--port` 指定端口；管理 T

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-25", "2026-12-27"]
    y-axis "stars" 152 --> 157
    line [154, 155, 156, 155, 154, 153, 155, 156]
```

2026-11-28 154 → 2026-12-27 156（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `2b42db700001` · [字段定义](../../DATASET.md)*
