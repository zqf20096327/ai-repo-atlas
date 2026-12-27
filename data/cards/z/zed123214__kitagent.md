# zed123214/kitagent

⭐ 100 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/zed123214/kitagent) · [官网](https://github.com/zed123214/kitagent) · 个人维护 · 中文 README

**面向算子开发与性能优化的开源 Coding Agent**

以 Python 3.12 编写的 Coding Agent Harness：在会话内修改算子代码、运行精度测试、与基线配对测速并生成报告。Core 运行时通过 Loop / LangGraph Graph 两种引擎执行模型与工具调用，提供 Web 工作台、CLI、TUI 三种交互入口，带工具审批、检查点恢复、Skills / MCP / Subagents 扩展与按会话创建 Pod 的 Kubernetes 沙箱。面向算子开发工程师，README 以 Ascend C 算子（Equal、SparseFlashAttentionGrad）为示例场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Loop 与 LangGraph Graph 双引擎，支持 SQLite 检查点在 Core 重启后续跑任务
- Web / CLI / TUI 三种入口共用运行时协议与工具审批机制
- 内置工具与 MCP 工具经同一套注册、参数校验与权限策略接入
- 按会话创建 Pod 的 Kubernetes 沙箱，支持资源限制与空闲回收

## 适用场景

- 让 Agent 修改算子实现并跑精度测试与配对测速
- Core 崩溃后从检查点续接未完成的开发任务
- 通过 Kubernetes 沙箱为多会话提供隔离工作区

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  面向算子开发的开源 Coding Agent Harness 在一次会话里修改算子、校验精度，并与基线配对测速。
> L212: |**模型接入**|Core 支持 Anthropic Messages 和 OpenAI Chat Completions，可在服务端配置模型与密钥。|
> L196: 本地开发使用 **Local** 工具环境；需要独立工作区时，启用 **Kubernetes Sandbox**，为每个会话按需创建 Pod。同一会话中的多轮任务与子 Agent 共用工作区，支持资源限制、网络策略、空闲回收和关

## 星数曲线

```mermaid
xychart-beta
    title "zed123214/kitagent 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-09", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 97 --> 111
    line [108, 109, 110, 101, 98, 99, 100, 100]
```

2026-11-28 108 → 2026-12-27 100（-8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `209e445af13c` · [字段定义](../../DATASET.md)*
