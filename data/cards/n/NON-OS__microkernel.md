# NON-OS/microkernel

⭐ 221 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 个人维护

**面向 AI 的隐私 Rust 微内核操作系统，本地 CPU 运行 LLM**

一个用 Rust 编写的 capability 微内核操作系统，以隐私为默认策略：无持久化（关机即清除内存）、默认经 Nym/Tor 联网、后量子签名（ML-DSA-65 + Ed25519）与 STARK 证明校验内核。AI 方面通过内置的 Tide 在 CPU 上运行本地 LLM，支持与 llama.cpp 对比的解码基准；Agent 构建软件需通过预密封的验收测试。配套 Lean 4 形式化证明（1,586 条定理）、Agora/NOX 应用市场机制。当前为 0.9.4 pre-release，未发布、未经外部审计。构建需 Nix flakes，make 命令编译内核与胶囊，QEMU 可启动开发镜像。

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

- Tide 引擎在 CPU 上运行本地 LLM，按硬件类（AVX2/AVX-512/VNNI/AMX）给出与 llama.cpp 的解码对比数据
- capability 微内核：52 位 capability 逐系统调用检查，无 capability 的调用返回 EPERM
- Lean 4 形式化证明 1,586 条定理，无 sorry；另有 120 个 Kani 有界模型检查
- 默认 Nym、备选 Tor 的隐私网络路由，无直接回退

## 适用场景

- 在自有硬件上运行本地 LLM 而不经外部网络
- 需要形式化验证与后量子签名的操作系统研究环境
- 以隔离 capsule 方式运行驱动、服务与应用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 219 --> 222
    line [221, 220, 221, 221]
```

2026-12-16 221 → 2026-12-22 221（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a443d029cad1` · [字段定义](../../DATASET.md)*
