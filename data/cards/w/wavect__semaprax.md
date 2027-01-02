# wavect/semaprax

⭐ 28 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/wavect/semaprax) · [官网](https://wavect.io/semaprax/) · 组织维护

**面向 LLM 与编码代理的 AI 原生编程语言**

Wavect GmbH 开发的开源系统编程语言，源码为 .spx 文件存于 Git。编译器生成语义程序图，代理可借此追踪调用者、检查函数契约，并针对所读取的精确修订版提出修改——补丁绑定 sha256 修订号，过期补丁会被拒绝。语言支持 @id 稳定标识、requires/ensures 契约、所有权与借用。程序经解释器运行，或编译为原生代码与 WebAssembly。另含源定义 Agents 生命周期，将模型提议与确定性授权分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 编译器输出语义程序图，支持按依赖层级/节点/字节限制上下文返回
- 语义补丁绑定修订版，版本变更时拒绝过期补丁
- 支持编译为原生代码与 WebAssembly，或解释器运行
- 类型化 Agent 生命周期：模型提议与确定性授权、效果执行分离

## 适用场景

- 让编码代理安全地重命名或修改函数并预览影响范围
- 为 LLM 提供受限大小的语义上下文而非整段源码
- 编写带契约检查与所有权校验的系统程序
- 构建模型提议、代码授权的运行时代理流程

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
    x-axis ["2026-12-21", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-12-21 25 → 2027-01-02 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `af6de6b2c64b` · [字段定义](../../DATASET.md)*
