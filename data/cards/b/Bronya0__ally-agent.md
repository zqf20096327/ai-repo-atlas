# Bronya0/ally-agent

⭐ 153 · Go · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**原生桌面 AI 编程助手：对话式理解与修改本地项目代码**

使用 Go 与 MyGo 构建的轻量桌面编程助手，覆盖 Windows、macOS 和 Linux。核心机制：对项目文件进行读取、搜索、编辑与删除（内置 ripgrep 和 fd，写入带工作区边界与原子写入保护）；授权 SSH 节点后可操作远程主机；支持并行子代理与多工作区。模型接入 OpenAI/Anthropic 协议及兼容服务，多 API Key 故障转移，通过系统提示词冻结与稳定前缀复用实现高 prompt 缓存命中率。支持 MCP、Skills 自动发现、JS/TS 插件与无头运行。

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

- 文件读写/搜索/编辑与 SSH 远程开发，发行包内置 ripgrep 和 fd
- 多工作区并行子代理，实时展示步骤、工具活动与 Token 用量
- MCP（stdio/SSE/Streamable HTTP）与 Skills 自动发现
- 本地 HTTP API 与 --headless 无头运行，供脚本与自动化工具调用

## 适用场景

- 在桌面上通过对话理解、搜索和修改本地项目代码
- 授权 SSH 节点后把开发任务交给远程主机执行
- 配置多个 API Key 做故障转移的日常编程助手
- 无头模式下用 HTTP API 把 AI 编程能力接入自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L26: - 读取、搜索、创建、编辑及删除项目文件，写入受工作区边界、文本匹配和原子写入保护；发行包内置 ripgrep 和 fd，无需额外安装。
> L34: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 143 --> 157
    line [144, 147, 149, 153, 154, 155, 156, 155, 154, 154]
```

2026-11-18 144 → 2026-12-17 154（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8da596b3d03e` · [字段定义](../../DATASET.md)*
