# NON-OS/microkernel

⭐ 219 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 使用场景的隐私后量子 Rust 微内核操作系统**

一个用 Rust 编写的 capability 微内核操作系统，面向在自有硬件上运行 AI 的场景。内核提供能力位权限检查、capsule 沙箱、ML-DSA-65+Ed25519 后量子签名与 STARK 证明的加载校验，配套 1,586 条 Lean 4 定理与 Kani 有界模型检查；关机/panic 时擦除内存实现无记忆会话；默认走 Nym 网络、备选 Tor。内置 Tide 运行时在 CPU 上运行本地 LLM，并支持代理（agent）在预密封验收测试约束下构建软件。构建仅需 Nix flakes，经 make 构建。0.9.4 为未发布预发布版本，未经外部审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Tide 运行时在 CPU 上运行本地 LLM（以 llama.cpp 为基准给出四类 x86 指令集解码数据）
- capability 微内核：52 个能力位、234 个原生系统调用、191 个 capsule
- 1,586 条无 sorry 的 Lean 4 定理与 122 个 Kani 有界模型检查
- 无记忆会话与默认 Nym/Tor 的隐私网络路由

## 适用场景

- 在自有硬件上以本地 CPU 推理方式运行 LLM
- 需要形式化验证与后量子签名的操作系统研究环境
- 以匿名网络默认路由运行桌面与开发工作负载

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **The private operating system for AI.**
> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 219 --> 222
    line [221, 220, 221, 220]
```

2026-12-16 221 → 2026-12-24 220（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `55a267625245` · [字段定义](../../DATASET.md)*
