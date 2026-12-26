# Bronya0/ally-agent

⭐ 155 · Go · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**轻量原生桌面 AI 编程助手：对话式理解与修改本地项目**

使用 Go 与 MyGo 构建的桌面编程助手，覆盖 Windows/macOS/Linux。核心机制：在工作区边界内读写编辑文件（内置 ripgrep 与 fd），执行短时与后台命令；可授权 SSH 节点做远程开发；多工作区与并行子代理并行推进任务；通过 OpenAI/Anthropic 及兼容协议接入模型服务，支持多 API Key 故障转移；支持 MCP、Skills、JS/TS 插件扩展与本地 HTTP API、无头运行。限制：macOS 12 不支持，macOS 包未公证需手动放行，Linux 需手动替换更新。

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

- 本地与 SSH 远程开发的文件读写、命令执行与批量传输
- 多工作区与并行子代理，任务中心查看日志与单独停止
- MCP（stdio/SSE/Streamable HTTP）、Skills 与 JS/TS 插件系统
- 本地 HTTP API 与 --headless 无头运行，可被脚本与 IDE 调用

## 适用场景

- 在本地项目中通过对话完成代码理解、搜索与批量修改
- 授权 SSH 节点后把编码任务交给远程主机执行
- 以无头模式与本地 HTTP API 集成到自动化工作流
- 同时管理多个工作区并用子代理并行处理任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L32: - 读取、搜索、创建、编辑及删除项目文件，写入受工作区边界、文本匹配和原子写入保护；发行包内置 ripgrep 和 fd，无需额外安装。
> L42: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 152 --> 157
    line [154, 155, 156, 155, 154, 153, 155, 155]
```

2026-11-27 154 → 2026-12-26 155（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b3ec6d2296dd` · [字段定义](../../DATASET.md)*
