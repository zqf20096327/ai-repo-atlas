# kujolang/kujo

⭐ 27 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/kujolang/kujo) · [官网](https://kujolang.ai) · 组织维护

**面向 AI 原生软件与本地自动化脚本的编程语言**

Kujo 是一门以 Rust 编写运行时的编程语言，定位为本地优先自动化、AI 原生软件与应用脚本。运行时以字节码 VM 为默认执行路径，保留树遍历解释器用于兼容与调试，开发版提供实验性自动 JIT。内置 AI 运行时机制包括确定性请求哈希、离线 record/replay cassettes、JSON Schema 校验、token 估算、密钥脱敏、向量数学与 AI 出口能力控制，并将 provider 路由、RAG 策略等交给包生态。附带包管理器 Kennel、格式化器、linter、LSP 与测试运行器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 ai_chat/ai_embedding/ai_tool_loop 等 AI 原语，共享 replay 与错误契约
- 无需 provider 凭据即可运行的 replay cassettes（KUJO_AI_REPLAY 严格模式）
- --untrusted 最小权限模型，--allow-ai 控制 AI 端点访问
- VM 默认执行，实验性 Cranelift JIT，配套 Kennel 包管理器

## 适用场景

- 编写需要可复现 AI 请求/回放的本地自动化脚本
- 在不信任的代码上做能力受限的 AI 脚本执行
- 以自带工具链（LSP/测试/格式化）开发应用脚本

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L7: Kujo is a programming language for local-first automation, AI-native software,
> L124: Core AI-native runtime mechanisms are implemented for deterministic request hashing, offline record/replay cassett
> L173: Kujo keeps deterministic mechanisms in the runtime and leaves provider routing,

## 星数曲线

```mermaid
xychart-beta
    title "kujolang/kujo 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 15 --> 28
    line [16, 27]
```

2026-12-24 16 → 2026-12-25 27（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `104e674d6769` · [字段定义](../../DATASET.md)*
