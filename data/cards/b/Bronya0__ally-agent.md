# Bronya0/ally-agent

⭐ 154 · Go · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**轻量原生桌面 AI 编程助手：对话理解与修改本地项目代码**

使用 Go 与 MyGo 构建的原生桌面 AI 编程助手，跨 Windows、macOS、Linux。通过对话读取/搜索/编辑项目文件、运行命令，支持多工作区、并行子代理、SSH 远程开发授权、分阶段工具调用编排。模型接入走 OpenAI/Anthropic 协议及兼容服务或 ChatGPT 登录，支持多 API Key 故障转移与 prompt 缓存。带 MCP、Skills、JS/TS 插件系统与本地 HTTP API，支持无头运行。安装从 Releases 下载安装包；配置与数据存于 ~/.ally_agent。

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
- 分阶段（stage）工具调用：同段并发、段间顺序、失败即停
- MCP（stdio/SSE/Streamable HTTP）、Skills 与 JS/TS 插件系统
- 本地 HTTP API 与 --headless 无头运行，可被脚本与自动化调用

## 适用场景

- 在桌面端通过对话理解并修改本地项目代码
- 授权 SSH 节点后把编码任务交给远程主机
- 用并行子代理拆分并执行复杂开发任务
- 通过本地 HTTP API 把编程助手集成进自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L34: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-04"]
    y-axis "stars" 120 --> 157
    line [124, 123, 142, 143, 144, 147, 149, 153, 154, 154]
```

2026-11-01 124 → 2026-12-04 154（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `484e489881f7` · [字段定义](../../DATASET.md)*
