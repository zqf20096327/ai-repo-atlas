# openai/jillclimb

⭐ 948 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/openai/jillclimb) · [官网](https://jillclimb.openai.chatgpt.site/) · 组织维护

**在进程内安全运行不可信 JavaScript/WASM 的 Rust 运行时**

jillclimb 是 OpenAI 发布的实验性 JavaScript 运行时（含 willclimb WebAssembly 解释器），用于在同一进程内运行不可信的 JS 与 WASM 代码。实现为 100% safe Rust，强制 `#![forbid(unsafe_code)]`，仅依赖 `core` 与第一方 crate，无外部依赖。宿主控制存储、I/O、时钟与随机数访问，可设置执行燃料与内存预算；支持版本化快照保存运行时状态与已消耗燃料，执行基于可暂停恢复的 Send futures。以库形式嵌入使用，提供浏览器 demo。项目处于早期阶段，不承诺正确性、安全性与稳定性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 100% safe Rust 实现，构建强制 `#![forbid(unsafe_code)]`，无外部依赖
- JavaScript 与 WebAssembly 解释器可独立嵌入或互相调用
- 宿主可控的 I/O/时钟/随机数访问与执行燃料、内存预算
- 版本化快照保存 JS realm 与 WASM store 的运行时状态

## 适用场景

- 在同一进程内沙箱运行不可信的 JavaScript 代码
- 需要暂停/恢复执行并保存运行时状态快照的嵌入场景
- 对执行燃料与内存用量需要宿主侧预算控制的嵌入环境

## 场景标签

 · 领域:开发工具/编程语言运行时

## 证据(README 行号)

> L3: jillclimb is a Rust runtime designed to run untrusted JavaScript and WebAssembly
> L20: You can embed jillclimb for JavaScript and
> L31: - The host supplies storage and controls access to I/O, clocks and randomness.

## 星数曲线

```mermaid
xychart-beta
    title "openai/jillclimb 星数(近 9 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 361 --> 1001
    line [414, 780, 857, 878, 907, 916, 927, 948, 948]
```

2026-12-21 414 → 2027-01-01 948（+534）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e7283af2922d` · [字段定义](../../DATASET.md)*
