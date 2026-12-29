# metask-ai/metacodes

⭐ 17 · Zig · MIT · 推送 2026-12-27 · [GitHub](https://github.com/metask-ai/metacodes) · [官网](https://app.metask-ai.com) · 组织维护 · 中文 README

**可嵌入任意宿主的 Zig 编码 agent 框架与终端 CLI**

以 Zig 从零编写的编码 agent 框架，核心定位是库而非应用：固定内核持有 agent 循环、权限、预算与形式化判定，插件只能收窄策略不能放宽。提供五种宿主接入面（Zig 模块、C ABI、Python/Node 包、headless NDJSON、HTTP/UDS 守护进程），附终端 CLI。内置 TinyKG 图记忆（BM25+图遍历，无嵌入模型）、多 agent 协作调度、四类插件与热交换 profile，支持 Anthropic/OpenAI/Gemini 协议及多家国产模型适配器，可选 Lean 4 形式化规则。安装脚本分发预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C ABI 嵌入：C/C++/Rust/Python/Node 等任何带 FFI 的宿主均可调用
- 固定内核：权限、预算、形式化判定不可被插件绕过或放宽
- TinyKG 图记忆：长期记忆与持久任务 DAG，BM25+图遍历检索
- CLI swarm 与 host-scheduled teams 支持多 agent 并行协作

## 适用场景

- 把 agent 循环嵌入编辑器、桌面应用、CI 或边缘设备
- 在单个守护进程内托管多会话、多 agent 团队
- 给编码 agent 加不依赖向量库的长期图记忆
- 用固定内核约束插件的权限与预算边界

## 场景标签

`Agent 框架` `编码 Agent` `Agent 记忆` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: metacodes is a coding-agent harness written from scratch in Zig. You can use
> L17: inside surfaces that let any program host it. Those surfaces are a Zig module,
> L156: - MCP and Skills;

## 星数曲线

```mermaid
xychart-beta
    title "metask-ai/metacodes 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-29"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-30 15 → 2026-12-29 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `24df9162833e` · [字段定义](../../DATASET.md)*
