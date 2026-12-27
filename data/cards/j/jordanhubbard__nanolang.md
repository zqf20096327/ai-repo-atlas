# jordanhubbard/nanolang

⭐ 646 · C · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/jordanhubbard/nanolang) · 个人维护

**为 LLM 编码场景设计的实验性编程语言**

NanoLang 是一门实验性编程语言，自称面向机器编写、人类阅读：使用显式语法并强制项目附带 shadow 测试。可转译为 C，或在 NanoISA 虚拟机（161 条可验证操作码）中运行字节码，FFI 调用可在独立进程中隔离。核心语义在 Coq 中完成机械证明（类型可靠性、确定性、大小步语义等价）。提供 LSP、DAP、VS Code 扩展、Web Playground 与 SDL2 示例浏览器；运行时包含能力机制、POSIX 服务 fabric 与 trap journal。通过 git clone 后 make 构建，原生解释器需要 libffi。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 转译到 C 或在 NanoISA VM 运行经过验证的字节码
- Coq 形式化证明：类型可靠性、进度、确定性与语义等价，无 Axiom/Admitted
- 支持代数效应、async/await、模式匹配与双记法（前缀/中缀）
- 自带 LSP、DAP 调试适配器与 VS Code 扩展

## 适用场景

- 作为编程语言设计的形式化验证实验参考
- 在 LLM 代码生成流程中以显式语法与 shadow 测试约束生成代码
- 配合 -pg 性能分析 JSON 供 agent 读取做优化循环

## 场景标签

 · 领域:编程语言/编译器

## 证据(README 行号)

> L7: **I am a programming language designed for machines to write and humans to read.** I use explicit syntax and require
> L9: I can transpile to C or run verified NanoISA bytecode in NanoVM. I support separate-process FFI on qualified routes.

## 星数曲线

```mermaid
xychart-beta
    title "jordanhubbard/nanolang 星数(近 13 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27"]
    y-axis "stars" 632 --> 647
    line [633, 634, 635, 636, 637, 639, 640, 641, 643, 644, 645, 646, 646]
```

2026-11-28 633 → 2026-12-27 646（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `10b79b3f3428` · [字段定义](../../DATASET.md)*
