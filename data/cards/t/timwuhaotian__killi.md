# timwuhaotian/killi

⭐ 56 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/timwuhaotian/killi) · [官网](https://timwuhaotian.github.io/killi/) · 个人维护

**终端里的 Rust 单二进制 AI 编码 agent，主打省 token 与低内存**

用 Rust 编写的终端 AI 编码 agent，发布为单个原生二进制（macOS arm64 与 Linux x64/arm64），无运行时依赖，启动 <10ms、运行一个 prompt 约占 18MB 内存。核心机制是固定系统提示与工具列表、历史只追加，使 70–90% 输入 token 命中服务商的 prompt cache。支持 MCP、子代理、swarm、计划模式、技能、hooks 与 AGENTS.md。不做命令审批，依赖 /undo 与 git 兜底；不支持 Windows、Intel Mac 与 LSP。作者自述处于早期但活跃开发阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单原生二进制 8.8–11.5MB，无运行时依赖，启动 <10ms
- 固定提示与工具列表 + 只追加历史，70–90% 输入 token 走 prompt cache
- 支持 MCP、子代理/swarm（最多 128 并行）、计划模式、skills、hooks、AGENTS.md
- 接受 OpenAI 兼容、Anthropic 兼容与 OpenAI Responses 协议，含 ChatGPT 订阅登录

## 适用场景

- 在终端里让 agent 读代码、改文件、跑命令完成编码任务
- 用 swarm 把模板任务拆给多个子代理并行处理
- 在长会话中控制 token 成本，依赖 prompt cache 降费

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **killi is a fast, tiny, free and open-source AI coding agent for your terminal**, written in
> L12: in under 10 ms, and uses about 18 MB of memory while running a prompt. It reads your code, runs commands and edits 
> L13: Anthropic-compatible or OpenAI Responses LLM, including ChatGPT subscriptions. It supports MCP

## 星数曲线

```mermaid
xychart-beta
    title "timwuhaotian/killi 星数(近 10 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-19", "2026-12-02", "2026-12-06"]
    y-axis "stars" 15 --> 59
    line [18, 24, 45, 52, 53, 55, 56, 55, 56, 56]
```

2026-11-01 18 → 2026-12-06 56（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `1a7d75899bb1` · [字段定义](../../DATASET.md)*
