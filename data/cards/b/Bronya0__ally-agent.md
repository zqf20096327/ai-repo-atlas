# Bronya0/ally-agent

⭐ 155 · Go · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Bronya0/ally-agent) · [官网](https://bronya0.github.io/ally-agent/) · 个人维护 · 中文 README

**轻量原生桌面 AI 编程助手：对话理解与修改本地项目代码**

使用 Go 与 MyGo 构建的原生桌面应用，支持 Windows/macOS/Linux。核心机制：代理在给定工作区内读取/搜索/编辑文件并运行命令，写入受边界与原子写入保护；支持授权 SSH 节点做远程开发、多工作区并行与并行子代理。模型侧支持 OpenAI/Anthropic 协议及兼容服务、ChatGPT 登录，多 API Key 故障转移，并冻结会话前缀以提高 prompt 缓存命中率。发行包内置 ripgrep 与 fd；通过 GitHub Releases 分发安装包，本地构建需 Go 1.27.3 与 Python 3.9+。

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

- 工作区内文件读写/搜索/编辑与命令执行，含 Diff 可视化与原子写入保护
- SSH 远程节点授权：读写远程文件、执行命令、批量传输文件
- MCP（stdio/SSE/Streamable HTTP）、Skills 自动发现、JS/TS zip 插件系统
- 无头运行与本地 HTTP API，供脚本/IDE/自动化调用

## 适用场景

- 通过对话让代理理解、检索并批量修改本地项目文件
- 授权 SSH 后在远程主机上执行开发任务
- 同时管理多个工作区并交给并行子代理处理复杂任务
- 用无头模式 + HTTP API 把代理接入自动化流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Ally Agent 是一款轻量的原生桌面 AI 编程助手，使用 Go 与 MyGo 构建，支持 Windows、macOS 和 Linux。通过对话理解项目、修改代码、运行命令，也可以授权 SSH 节点，把工作交给远程主机。
> L40: - 支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 及兼容服务，也可通过 ChatGPT 登录接入已授权账号的模型。

## 星数曲线

```mermaid
xychart-beta
    title "Bronya0/ally-agent 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-24"]
    y-axis "stars" 152 --> 157
    line [153, 154, 155, 156, 155, 154, 153, 153]
```

2026-11-25 153 → 2026-12-24 153（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dee1d9a95327` · [字段定义](../../DATASET.md)*
