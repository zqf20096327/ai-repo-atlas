# EastStarAI/sanad-agent

⭐ 48 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/EastStarAI/sanad-agent) · [官网](https://sanad.eaststarai.com) · 组织维护 · 中文 README

**跨平台 AI 开发 agent 与客户端，本地/远程统一管理**

由 EastStar AI 开发的开源 AI agent：原生 Dart agent 运行在用户本地或远程服务器上，通过 Flutter 客户端（桌面/移动/Web）统一连接管理。支持离线本地模型（Ollama/LM Studio/llama.cpp）、多 provider 多账号配置、工作区隔离、MCP 服务器与技能、会话中途转向（steering）、并行任务恢复，以及带 REPL、一次性任务、工作区管理与诊断命令的 CLI。用户路径直接下载安装包，开发路径提供源码构建工具链。Windows 安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线运行：Ollama、LM Studio、llama.cpp 无网络可用
- 一套客户端管理多台桌面与无头服务器上的 agent
- 运行中转向（steering）、任务队列与断线后状态恢复
- 工作区级隔离的权限、provider、MCP 服务器与记忆文件（SOUL.md/USER.md/MEMORY.md）

## 适用场景

- 在本地离线环境运行编码 agent 处理项目任务
- 用桌面/手机/Web 客户端统一管理多台服务器上的 agent
- 通过 CLI REPL 或管道执行一次性 prompt 任务
- 为不同工作/个人账号配置多个 provider 实例

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A local-first, cross-platform AI agent for your computers and servers—all managed from one interface.
> L15: Sanad Agent runs a native Dart agent close to your files and tools. Use it
> L34: |**Local-first, including offline use**|Connect the desktop client directly to the native Dart agent. With Ollama, 

## 星数曲线

```mermaid
xychart-beta
    title "EastStarAI/sanad-agent 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-12-03 47 → 2027-01-02 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7c85f5031568` · [字段定义](../../DATASET.md)*
