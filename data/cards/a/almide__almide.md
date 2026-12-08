# almide/almide

⭐ 36 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/almide/almide) · [官网](https://almide.github.io/docs/) · 组织维护 · 中文 README

**面向 LLM 编写代码的静态类型语言，错误即给修复**

Almide 是为 AI 编写和编辑的代码设计的静态类型编程语言：编译器在编写时指出错误并给出具体修复（如 E010 非穷尽 match 诊断），同一份源码编译为原生二进制（经 Rust）与 WebAssembly，输出字节一致。提供 `almide verify` 校验 wasm 模块的 witness 并绑定 SHA-256，发布资产带 Sigstore 证明。预 1.0 状态，LLM 相关表层通过 dialect epoch 变更并附迁移诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 诊断信息直接给出具体修复代码
- 单源码编译原生二进制与 WebAssembly，字节一致输出
- Perceus 风格所有权推断，无 GC 无生命周期标注
- 内置 test/fmt/check 工具与 effect 显式传播

## 适用场景

- 让 LLM 生成或修改 Almide 代码并在编译期捕获错误
- 同一程序发布原生与 wasm 双目标产物
- 对发布产物做签名与校验和验证

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L21: Almide is a statically-typed language for code that AI writes and edits. The claim is not that the model gets it ri
> L97: - What is measured — LLM writability, byte identity, memory safety, size and speed, each dated and gated · benchmar

## 星数曲线

```mermaid
xychart-beta
    title "almide/almide 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-20", "2026-12-08"]
    y-axis "stars" 35 --> 38
    line [36, 37, 36, 36]
```

2026-11-08 36 → 2026-12-08 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `ed7b047378f0` · [字段定义](../../DATASET.md)*
