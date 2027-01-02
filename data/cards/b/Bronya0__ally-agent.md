# Bronya0/ally-agent

⭐ 163 · Go · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**轻量原生桌面 AI 编程助手，对话式开发本地与远程项目**

使用 Go 与 MyGo 构建的原生桌面编程助手，支持 Windows、macOS 和 Linux。通过对话执行文件读写、工作区搜索、命令运行与任务管理；授权 SSH 节点后可操作远程主机并传输文件。支持多工作区并行与子代理分工，提供 MCP（stdio/SSE/Streamable HTTP）、Skills 自动发现、JS/TS 插件系统与本地 HTTP API 及无头运行模式。模型接入需自备 API Key 或通过 ChatGPT 登录；会话工具配置可切换聊天模式禁用工具，Python PTC 模式需本机 Python 3。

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

- SSH 远程开发：读写远程文件、执行命令、批量传输文件
- 多工作区并行与并行子代理，主代理处理子代理缺决
- MCP（stdio/SSE/Streamable HTTP）与 JS/TS zip 插件系统
- 本地 HTTP API 与 --headless 无头运行，可被脚本/IDE 调用

## 适用场景

- 在桌面端通过对话理解和修改本地项目代码
- 授权 SSH 后把编码任务交给远程主机执行
- 同时管理多个项目的聊天会话与任务
- 通过插件或本地 HTTP API 将助手接入自己的工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L32: - 读取、搜索、创建、编辑及删除项目文件，写入受工作区边界、文本匹配和原子写入保护；发行包内置 ripgrep 和 fd，无需额外安装。
> L42: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 152 --> 164
    line [154, 155, 156, 155, 154, 153, 155, 156, 159, 163, 163]
```

2026-12-04 154 → 2027-01-02 163（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `6bd085306914` · [字段定义](../../DATASET.md)*
