# ginkida/gokin

⭐ 113 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ginkida/gokin) · [官网](https://gokin.ginkida.dev) · 个人维护

**开源终端 AI 编码助手，支持 GLM/DeepSeek/Ollama 三家模型**

一个面向终端的编码 agent：用户以自然语言发起请求，Gokin 调用所选模型完成代码讲解、文件操作、代码搜索、shell 命令、git 工作流与任务管理，内置 59 个工具并支持 MCP，可运行 5 个共享内存的并行 agent。强调零遥测与直连所选 provider：密钥在发送前自动脱敏，全程强制 TLS，支持 Ollama 本地离线运行。提供无 TUI 的 headless/CI 模式与 JSON/stream-json 输出，并维护一份 Claude Code 兼容性矩阵。需 Go 1.25+ 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个内置工具加 MCP，5 个共享内存的并行 agent
- 密钥自动脱敏、强制 TLS、零遥测、无代理中转
- 支持 GLM（默认）、DeepSeek、Ollama（本地离线）三种接入
- headless/CI 模式，输出 json 与 stream-json 流记录

## 适用场景

- 在终端用自然语言让 AI 修改代码、跑测试并修复失败
- 在 CI 或脚本中以 headless 模式批量执行 AI 编码任务
- 在离线或隐私敏感环境下通过 Ollama 本地运行编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11:  AI-powered coding agent for your terminal GLM · DeepSeek · Ollama — 100% open source
> L23: Most AI coding tools are closed-source, route your code through third-party servers, and give you zero control over
> L42: |**Gokin + GLM Coding Plan**|Subscription|**Default** — GLM-5.3-Flash, 1M context, low/high/max reasoning and nativ

## 星数曲线

```mermaid
xychart-beta
    title "ginkida/gokin 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-30", "2027-01-01"]
    y-axis "stars" 109 --> 114
    line [110, 111, 112, 111, 112, 113, 113]
```

2026-12-03 110 → 2027-01-01 113（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4de81e64cd3b` · [字段定义](../../DATASET.md)*
