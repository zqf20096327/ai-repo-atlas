# dadwritestech/parmanu

⭐ 17 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dadwritestech/parmanu) · [官网](https://parmanu.dev) · 个人维护

**面向小参数本地开源模型的终端编程 Agent**

在项目目录中运行的 CLI 编码代理，核心设计是让 9B 级小模型先做规划、运行项目自带的检查命令、必要时向用户求助，而不是直接猜测输出。通过 OpenAI 兼容协议连接 llama.cpp、vLLM 等本地推理服务器，也支持云端 provider。功能覆盖会话分支/回溯/导出、权限模式、子代理、MCP 服务器、技能与提示模板、从历史会话账本学习技能（anu learn），并提供 headless、RPC 与 SDK 形态。npm 分发预编译二进制，也可脚本或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接任意 OpenAI 兼容服务器（llama.cpp、vLLM 等）
- 会话分支 /rewind /fork /tree 与检查命令驱动的规划机制
- 兼容 Claude Code 的权限规则、agent 文件、hooks 与 .mcp.json
- anu learn 从历史会话账本归纳可审核的技能

## 适用场景

- 在终端里用本地小模型修测试、改代码
- 为一个提示词生成完整小型浏览器应用
- 通过 headless/RPC/SDK 把编码代理嵌入自己的程序

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: A coding agent for small local models. parmanu makes a 9B model plan, run your checks, and ask for help instead of 
> L15: It talks to any OpenAI-compatible server (llama.cpp, LlamaForge, vLLM) and works in your project directory.

## 星数曲线

```mermaid
xychart-beta
    title "dadwritestech/parmanu 星数(近 10 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4 --> 18
    line [5, 9, 8, 9, 10, 14, 15, 16, 17, 17]
```

2026-12-06 5 → 2027-01-01 17（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8f96c2e3341f` · [字段定义](../../DATASET.md)*
