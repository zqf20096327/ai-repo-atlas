# kujolang/kujo

⭐ 40 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kujolang/kujo) · [官网](https://kujolang.ai) · 组织维护

**面向 AI-native 软件的本地优先脚本语言及运行时**

Kujo 是一门以 Rust 实现的编程语言，定位为本地优先自动化、AI-native 软件与应用脚本。运行时以字节码 VM 为默认执行路径，保留树遍历解释器用于兼容与调试，并含实验性 AOT 编译器（需 --features experimental-aot，仅 Linux x86-64）。内置 ai_chat/ai_embedding/ai_tool_loop 等 AI 原语，提供确定性请求哈希、离线录像/回放 cassette、JSON Schema 校验、token 估算与秘密脱敏；通过 --untrusted 与 --allow-ai 等能力开关做最小权限控制，配套包管理器 Kennel、LSP、格式化器与测试运行器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 ai_chat/ai_stream_chat/ai_embedding/ai_tool_loop 等 AI 原语，共享回放与错误契约
- 确定性 AI 请求哈希与离线 record/replay cassette，无需真实凭据即可运行回放示例
- --untrusted 加能力开关（--allow-fs-read/--allow-ai/--deny-private-net）的最小权限执行
- 配套包管理器 Kennel、LSP、格式化器、测试运行器与机器可读输出契约

## 适用场景

- 编写需要调用 LLM 并可离线回放测试的自动化脚本
- 在不信任的代码上以最小权限运行 AI agent 脚本
- 构建带包管理与锁文件确定性工作流的应用脚本

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L7: Kujo is a programming language for local-first automation, AI-native software,
> L139: Core AI-native runtime mechanisms are implemented for deterministic request hashing, offline record/replay cassett
> L190: Kujo keeps deterministic mechanisms in the runtime and leaves provider routing,

## 星数曲线

```mermaid
xychart-beta
    title "kujolang/kujo 星数(近 7 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 42
    line [16, 27, 35, 38, 39, 40, 40]
```

2026-12-24 16 → 2027-01-02 40（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `f3000aba30c2` · [字段定义](../../DATASET.md)*
