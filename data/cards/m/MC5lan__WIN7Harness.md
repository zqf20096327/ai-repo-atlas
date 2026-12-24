# MC5lan/WIN7Harness

⭐ 19 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MC5lan/WIN7Harness) · [官网](https://mc5lan.github.io/) · 个人维护 · 中文 README

**Win7 SP1 老机器上的本地 AI 编程智能体，单 exe 零依赖**

运行在 Windows 7 SP1 上的本地 AI 编程智能体，纯 Go 静态链接为单文件 exe，界面用 Win32 GDI/Canvas 自绘，不依赖 WebView2/.NET/Electron。通过 OpenAI Chat Completions 兼容端点接入 DeepSeek、Moonshot、Ollama、LM Studio、vLLM 等云端或本地模型；提供文件读写、代码搜索、符号索引、Git 操作、MCP、子代理与 9 个内置技能包。安装包与便携（U 盘）两种方式，本地模型路径可完全离线使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 OpenAI 兼容端点接入云端与本地模型，本地模型（Ollama/vLLM/LM Studio）无需云端 Key
- 编程智能体能力：文件读写、符号索引、Git 提交/回滚、MCP、子代理、9 个内置技能包
- Win32 GDI/Canvas 自绘原生界面，单 exe 不依赖新系统运行库
- U 盘便携模式，API Key 用 U 盘密码 + AES-256-GCM 加密

## 适用场景

- 在内网/离线环境的 Win7 老机器上运行 AI 编程助手
- 配合本地 Ollama/vLLM 模型做无需云端的代码任务
- 用 U 盘便携模式在不同电脑间携带配置与会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  在 Windows 7 SP1 上运行的本地 AI 编程智能体。
> L62: |🤖 **模型接入**|OpenAI Chat Completions 兼容端点：OpenCode Go / Go Plus、DeepSeek、Moonshot、GLM、通义、SiliconFlow、Ollama、LM Studi
> L63: |🛠️ **编程智能体**|读 / 写 / 改文件、代码搜索、符号索引、命令执行、测试、Git 提交 / 回滚、补丁逐段审阅、项目长期记忆、内置技能包（9 个随 exe 分发）、MCP、子代理、并发任务。|

## 星数曲线

```mermaid
xychart-beta
    title "MC5lan/WIN7Harness 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4 --> 20
    line [5, 7, 8, 9, 10, 12, 14, 15, 16, 19, 19]
```

2026-11-30 5 → 2026-12-24 19（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `7c927f37d60c` · [字段定义](../../DATASET.md)*
