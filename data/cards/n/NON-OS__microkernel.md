# NON-OS/microkernel

⭐ 220 · Rust · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/NON-OS/microkernel) · [官网](https://nonos.software) · 组织维护

**面向 AI 使用场景的隐私后量子 Rust 微内核操作系统**

用 Rust 编写的能力微内核操作系统，宣称以隐私为核心：默认经 Nym、可选 Tor 的网络路由，无安装即不留存的失忆式会话，能力位系统调用检查与 capsule 隔离。附带 Tide CPU 本地 LLM 推理组件（以 llama.cpp 为基线给出解码吞吐对比）与 NOX 代币的应用分发机制（Agora）。内核性质用 Lean 4 定理与 Kani 有界模型检查表述。README 声明 0.9.4 未发布、未做外部审计，构建需 Nix flakes。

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

- 能力微内核：每次系统调用检查能力位，超出 manifest 的调用被终止
- Tide 组件在 CPU 上运行本地 LLM，权重共享读取按波次推进会话
- Lean 4 证明语料（1,586 条定理，无 sorry）与 122 个 Kani 有界模型检查
- 失忆式设计：关机清除设备缓冲、进程内存、密钥库与堆

## 适用场景

- 在自有硬件上运行默认走匿名网络的操作系统
- 在 CPU 上本地运行小型代码模型（如 Qwen2.5-Coder 1.5B）
- 研究能力式微内核与形式化验证的实现方式

## 场景标签

`网络安全` `推理引擎` · 领域:学习与行业

## 证据(README 行号)

> L3: **The private operating system for AI.**
> L14:  Private by default Nothing is kept unless the person installs. Nym by default, Tor the alternative, and no silent 

## 星数曲线

```mermaid
xychart-beta
    title "NON-OS/microkernel 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 218 --> 222
    line [221, 220, 221, 220, 219, 220, 220]
```

2026-12-16 221 → 2026-12-28 220（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d8e8f3d71f6e` · [字段定义](../../DATASET.md)*
