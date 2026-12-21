# Bronya0/ally-agent

⭐ 153 · Go · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**桌面端 AI 编程助手：对话理解项目、改码与远程开发**

使用 Go 与 MyGo 构建的原生桌面 AI 编程助手，支持 Windows、macOS 和 Linux，通过安装包分发。功能覆盖工作区文件的读写搜索（内置 ripgrep 和 fd）、可视化 Diff、SSH 远程开发、多工作区与并行子代理、MCP 工具接入、Skills 加载、JS/TS 插件系统、本地 HTTP API 与无头运行。模型侧支持 OpenAI、Anthropic 及兼容服务，可配置多 API Key 故障转移与 prompt 缓存。新用户默认开启桌宠形象。源码构建需 Go 1.27.3 与 Python 3.9+。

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

- SSH 授权后读写远程文件、执行命令并批量传输文件
- 多工作区并行开发与并行子代理，任务中心查看日志
- MCP 支持 stdio/SSE/Streamable HTTP，zip 即装 JS/TS 插件
- 本地 HTTP API 与 --headless 无头运行，供脚本与 IDE 集成

## 适用场景

- 在桌面端通过对话让 AI 读写本地项目文件并执行命令
- 授权 SSH 节点后把开发任务交给远程主机
- 接入多个模型服务并按优先级故障转移 API Key
- 无桌面环境下以无头模式提供本地 HTTP API 供自动化调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L40: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21"]
    y-axis "stars" 148 --> 157
    line [149, 153, 154, 155, 156, 155, 154, 153, 153]
```

2026-11-22 149 → 2026-12-21 153（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e489553c5c7d` · [字段定义](../../DATASET.md)*
