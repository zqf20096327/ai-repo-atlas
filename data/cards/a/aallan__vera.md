# aallan/vera

⭐ 431 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/aallan/vera) · [官网](https://veralang.dev/) · 个人维护

**为 LLM 编写而设计的可验证编程语言与工具链**

Vera 是一种面向大语言模型编写代码的编程语言：无变量名、以结构化引用（@Int.0 等）指代值，函数强制携带 requires/ensures 契约与显式类型化效果（Inference/Http 等），由 vera check/vera verify 借助 Z3 求解器静态证明或在运行时检查，编译目标为 WebAssembly，可在命令行、浏览器和 WASI 0.2 主机运行。诊断信息以面向模型的指令形式输出，含稳定错误码与 JSON 结构化输出。通过 PyPI 发行 veralang 包，源码安装含示例、规范与一致性套件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 强制契约（requires/ensures）经 Z3 静态证明，未证项转为运行时检查
- 无变量名设计，以结构化绑定引用替代命名
- 类型化效果系统，LLM 推理与 HTTP 调用须在签名中声明
- 诊断含修复代码示例与规范引用，支持 --json 输出

## 适用场景

- 让 LLM agent 生成带契约、可机器验证的程序
- 以类型系统从源头阻止 SQL 注入类模式
- 将验证过的程序编译为 WebAssembly 在多端运行

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: **Vera** (v-ERR-a) is a programming language designed for large language models to write. The name comes from the L
> L27: Vera addresses this by making everything explicit and verifiable. The model doesn't need to be right; it needs to b
> L158: The workflow: an LLM agent writes Vera with mandatory contracts; vera check and vera verify check every type and p

## 星数曲线

```mermaid
xychart-beta
    title "aallan/vera 星数(近 8 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-29"]
    y-axis "stars" 424 --> 432
    line [425, 426, 427, 428, 429, 430, 431, 431]
```

2026-11-30 425 → 2026-12-29 431（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5abbdf34cfef` · [字段定义](../../DATASET.md)*
