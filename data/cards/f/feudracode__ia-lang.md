# feudracode/ia-lang

⭐ 3 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/feudracode/ia-lang) · [官网](https://feudracode.github.io/ia-lang/) · 个人维护

**为 AI 代理编写代码而设计的静态验证编译型语言**

IA (.ia) 是一门以 Rust 实现的编译型编程语言，单一 TypedIR 同时编译到 WebAssembly 与 Cranelift 原生 x86_64/ARM64 后端。语言层面默认函数 [pure]，[io]/[fs]/[net]/[unsafe] 需显式声明并静态检查；提供 requires/ensures 契约、ia fuzz 属性模糊测试、ia verify 符号验证与混合内存（Rc/Arena/unsafe）。针对 AI 编码代理提供 doc_ia/ 手册、MCP 服务器、LSP、JSON 诊断与 ia surface 上下文压缩工具。通过 cargo 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 TypedIR 编译到 WASM 与 Cranelift 原生双后端并做一致性校验
- 静态副作用检查、穷尽 match 与 requires/ensures 契约自动 fuzz
- 面向 LLM 的 MCP 服务器（ia_check/ia_fuzz/ia_fix 等 7 个工具）与 LSP
- ia surface 输出去函数体的签名/契约以压缩上下文 token

## 适用场景

- 让 AI 编码代理在带契约验证的语言中编写系统软件
- 将 .ia 程序打包为 dmg/AppImage/deb 等分发包
- 在浏览器 Playground 中交互式编辑并热重载 MVU 网页应用

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10:  One compact, strictly verified language designed for AI-assisted &amp; systems software engineering.
> L143: - **LSP (`ia lsp`)**: live diagnostics, one-click Quick Fix code actions from `suggested_patches`, hover signature

## 星数曲线

```mermaid
xychart-beta
    title "feudracode/ia-lang 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `832d8011a7b9` · [字段定义](../../DATASET.md)*
