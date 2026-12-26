# rand/ananke

⭐ 10 · Zig · NOASSERTION · 推送 2026-03-03 · [GitHub](https://github.com/rand/ananke) · [官网](https://ananke.run) · 个人维护

**令牌级约束驱动的代码生成框架**

将代码生成建模为受约束搜索而非事后修补的令牌预测：Clew 通过 tree-sitter 从 14 种语言的源码中提取语法、类型、导入等约束，Braid 将其编译为 ConstraintIR，Maze 通过 sglang/vLLM + llguidance 在解码时执行硬约束屏蔽与软约束 logit 重加权。支持声明式 DSL（Ariadne）、FIM 补全、类型居住性分析，并提供 VS Code/Neovim/LSP 编辑器集成。需 Zig 与 Rust 构建；Anthropic API 与 Modal GPU 推理为可选；许可证为 All Rights Reserved。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 硬约束（语法/类型/导入）在令牌级精确屏蔽，软约束（控制流/语义）进行 logit 重加权
- CLaSH 五域约束代数在解码时融合为单一逐令牌决策，开销低于每令牌 50us
- Clew 经 tree-sitter 解析支持 14 种语言的约束提取
- 提供 VS Code/Neovim 扩展与 LSP 实现

## 适用场景

- 按团队隐含规范约束 AI 代码补全
- 在生成时强制语法、类型与导入正确性
- IDE 内的受约束 FIM 补全

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: Ananke takes a different approach: treat code generation as constrained search, not token prediction with post-hoc 
> L26: **Maze** (Rust) orchestrates constrained generation via sglang/vLLM + llguidance. At decode time, five CLaSH domain

## 星数曲线

```mermaid
xychart-beta
    title "rand/ananke 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ef1b2ccdd013` · [字段定义](../../DATASET.md)*
