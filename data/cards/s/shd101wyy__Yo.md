# shd101wyy/Yo

⭐ 46 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/shd101wyy/Yo) · [官网](https://shd101wyy.github.io/Yo/) · 个人维护 · 中文 README

**为 LLM 编写、人类可读设计的编译型系统编程语言**

编译到 C11 的系统编程语言，由 C 编译器完成最终编译，编译器自身用 Yo 编写并自举。特性包括所有权/借用检查、默认内存安全（裸指针与 C 调用须置于 unsafe(...) 内）、显式分配器、requires/ensures 运行时契约（本版本无证明命令，不可运行子句计为 unchecked）、编译期求值、async/await 与线程并行、C 互操作、构建系统与包管理。面向 agent 提供工具链：yo context 输出与已安装版本匹配的语言指南，yo explain/yo fix 给出编码诊断，另有 yo lsp 语言服务器与 VS Code 扩展。当前为进行中状态，作者声明尚未就绪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 所有权/借用检查与 unsafe(...) 边界的默认内存安全
- requires/ensures 契约在每个构建中运行时断言
- agent 工具链：yo context 语言指南、yo explain/yo fix 诊断
- 编译到 C11，支持 WebAssembly 目标与 yo.toml 包管理

## 适用场景

- 让编码 agent 生成系统级程序并由编译器做安全检查
- 在无预编译包的平台用 --from-source 自行构建编译器
- 通过 yo lsp 与 VS Code 扩展获得编辑器支持

## 场景标签

 · 领域:编程语言/开发工具

## 证据(README 行号)

> L11: **Written by models. Checked by the compiler. Read by people.**
> L13: Yo is a compiled systems language designed for LLMs to write safe, correct and
> L35: - Tooling for agents — `yo context` (the language guide for the installed version), coded diagnostics with `yo expl

## 星数曲线

```mermaid
xychart-beta
    title "shd101wyy/Yo 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 42 --> 47
    line [44, 43, 44, 45, 46, 46]
```

2026-11-27 44 → 2026-12-26 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `da46c45ec10e` · [字段定义](../../DATASET.md)*
