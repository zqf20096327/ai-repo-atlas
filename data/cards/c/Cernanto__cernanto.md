# Cernanto/cernanto

⭐ 48 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Cernanto/cernanto) · [官网](https://cernanto.com) · 个人维护

**用英文编写、编译为 TypeScript 的 AI agent 编程语言与运行时**

Cernanto 是一种面向 AI agent 与工作流的编程语言：用户在 .cern.md 文件中用英文描述流程，编译器生成带测试的 TypeScript，运行时提供崩溃恢复、追踪、扩缩容与 systemd 多机高可用。区分编译型 agent（代码决策、可校验模型提案）与循环型 agent（模型选择下一步），部署的每个 agent 自动暴露 MCP 服务器与 HTTP API。需 Node.js 26+，npm 全局安装，可复用 Claude Code/Codex 等已有登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 英文源码编译为带测试的 TypeScript，包内含源码/实现/测试/契约
- 持久执行：日志记录调用、计时器与模型回答，崩溃后从断点恢复
- 编译型 agent 中代码可校验模型提案（如核对原始订单中的料号）
- 每个部署的 agent 自带 MCP 服务器与 HTTP API，可被编码助手调用

## 适用场景

- 用英文描述并维护会随业务规则频繁变更的 agent 流程
- 需要任务在进程崩溃后自动续跑的长时工作流
- 把内部问答/审批类 agent 通过 MCP 接入编码助手或自有应用

## 场景标签

`Agent 框架` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L12: When a model chooses every step, it can skip one. **Cernanto is a programming language for AI agents and workflows.
> L30: In a **compiled agent**, code decides when to act. In a **loop agent**, a model can choose the next tool as new evi
> L42: If you already use Claude Code, Codex, Antigravity or Grok Build, Cernanto can use your existing sign-in. On the fi

## 星数曲线

```mermaid
xychart-beta
    title "Cernanto/cernanto 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-25 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a472100a9401` · [字段定义](../../DATASET.md)*
