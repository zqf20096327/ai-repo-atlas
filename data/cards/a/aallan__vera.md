# aallan/vera

⭐ 431 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/aallan/vera) · [官网](https://veralang.dev/) · 个人维护

**为 LLM 编写代码设计的可验证编程语言**

Vera 是一门面向大型语言模型编写场景的编程语言：无变量名（以 @Int.0 等结构化引用替代命名）、强制 requires/ensures 契约、类型化代数效应，程序编译为 WebAssembly，可在命令行、浏览器或 WASI 主机运行。vera verify 用 Z3 求解器静态证明契约，无法证明的转为运行时检查；错误诊断包含原因、修复示例与规范引用，可经 --json 输出并反馈给写代码的 agent。通过 PyPI 分发 veralang，附 LSP 与 SKILL.md 支持编辑器/agent 集成。旧版 macOS 与低 glibc 的 Linux aarch64 明确不支持。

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

- 无变量名设计，以结构化引用替代命名以规避命名相关错误
- 强制契约 + Z3 静态证明，不可证明项降级为运行时检查
- 类型化效应签名：调用 LLM 或 HTTP 需显式声明 <Inference>/<Http>
- SQL 查询文本须写入源码，外部数据只能经 ? 占位符传入

## 适用场景

- 让 LLM agent 在强制契约与自动验证下生成代码
- 编写编译到 WebAssembly 并在多宿主运行的可验证程序
- 在类型检查层面阻止 SQL 注入写法

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L23: Programming languages have always co-evolved with their users. Assembly emerged from hardware constraints. C from o
> L114: The GitHub source route is the recommended environment for agents and for
> L158: The workflow: an LLM agent writes Vera with mandatory contracts; vera check and vera verify check every type and p

## 星数曲线

```mermaid
xychart-beta
    title "aallan/vera 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 423 --> 432
    line [424, 425, 426, 427, 428, 429, 430, 431, 431]
```

2026-11-25 424 → 2026-12-24 431（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bfb1921edb70` · [字段定义](../../DATASET.md)*
