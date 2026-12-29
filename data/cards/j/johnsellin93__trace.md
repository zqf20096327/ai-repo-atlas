# johnsellin93/trace

⭐ 27 · Shell · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/johnsellin93/trace) · 个人维护

**把 ChatGPT 通过 MCP 接入终端的取证式调试引擎**

Trace MCP 运行在用户本机或 VM 上，向 ChatGPT 及 MCP 客户端提供受限的只读证据工具：函数定位、定向文本搜索、符号/行区间抽取、文件与符号级差异比较、单次最多八项证据批量请求、会话级 ID 与去重、SHA-256 输入哈希验证。通过 OpenAI Secure MCP Tunnel 或本地 stdio 连接，不提供通用 shell 工具与源码修改工具。当前处于 MCP feature-branch preview 阶段，公开安装器的端到端隧道测试仍在进行；依赖 Python 3.10+、ripgrep、Git 等本地工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 九个受限只读工具：定位、抽取、比较、批量、追踪、验证
- 证据带稳定 ID、源哈希与调查历史，支持增量传递与去重
- 单一源根目录控制 + 一次性暂存工作区，无通用 shell 工具
- 支持 Secure MCP Tunnel、本地 stdio 与原始终端 CLI 三种工作流

## 适用场景

- 让 ChatGPT 在本机代码库中基于源码证据调查回归问题
- 在 VM 中向 MCP 客户端开放指定目录的受限代码检索
- 对比两个版本的符号实现并核验证据未被篡改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Connect ChatGPT directly to your terminal.**
> L10: Trace is an evidence-first debugging engine for ChatGPT and MCP clients. It
> L14: Connect it through OpenAI Secure MCP Tunnel, use local MCP over stdio, or keep

## 星数曲线

```mermaid
xychart-beta
    title "johnsellin93/trace 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-30 27 → 2026-12-29 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `a2fa1d02be0b` · [字段定义](../../DATASET.md)*
