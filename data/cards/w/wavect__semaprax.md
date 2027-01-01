# wavect/semaprax

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/wavect/semaprax) · [官网](https://wavect.io/semaprax/) · 组织维护

**AI 原生系统编程语言：编译器为编码 agent 提供语义图**

由 Wavect GmbH 开发的开源编程语言，以 .spx 源文件配合 Git 使用。编译器生成语义程序图，供编码 agent 追踪调用者、检查契约并针对特定 revision 提出修改；函数通过 @id 获得稳定身份，契约（requires/ensures）与效果、所有权纳入语言语义。程序可用解释器运行，或编译为原生代码与 WebAssembly。源定义的 Agent 将模型提案与确定性授权、效果执行分离。无 AI 模型或 API key 也可编写、检查和运行普通程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译器暴露语义程序图，agent 可追踪调用者与契约并提交修订绑定的补丁
- 语义补丁检查基础 revision 与语义约束，拒绝过期补丁
- 支持编译到原生代码或 WebAssembly，也可解释执行
- 内置 MCP 端点、LSP 与 Rust 嵌入 API，生成项目含 AGENTS.md

## 适用场景

- 让编码 agent 在重命名等修改前预览语义影响并校验补丁时效
- 通过类型化的 Agent 生命周期将模型提案与授权执行解耦
- 编写支持契约检查与所有权分析的普通系统程序

## 场景标签

 · 领域:编程语言/开发者工具

## 证据(README 行号)

> L3: ## An AI-native programming language for LLMs and AI coding agents
> L7: Coding agents use a compiler-generated semantic program graph to trace callers,
> L50: You can write, check, and run ordinary Semaprax programs without an AI model or API key.

## 星数曲线

```mermaid
xychart-beta
    title "wavect/semaprax 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-12-21 25 → 2027-01-01 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7083f799886d` · [字段定义](../../DATASET.md)*
