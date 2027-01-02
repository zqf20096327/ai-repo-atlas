# jacksonjp0311-gif/phase-attn

⭐ 41 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/jacksonjp0311-gif/phase-attn) · [官网](https://jacksonjp0311-gif.github.io/phase-attn/) · 个人维护

**超长上下文 KV 压缩引擎：零重训压缩注意力缓存并挂载记忆包**

PhaseAttn 是一套针对 Transformer 注意力 KV 缓存的压缩与记忆机制实现：通过 E8 格点量化、phase_q2 量化、L4 Sleep 合并与 3 层分形记忆层级（FP16 精确层/活动环形/深档案），在不重训权重的前提下压缩 KV 显存并支持 256K+ 上下文；提供 .phasepkt 记忆包格式、Python 库（cartridge/observatory/multipole 等）以及针对 llama.cpp 的 Vulkan 补丁。配套在 Hugging Face 发布 PhaseGemma4 与 PhaseQwen4 模型、白皮书 PDF 和 WebGPU 演示。面向长上下文推理研究者与工程使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零重训 KV 压缩，官方数据 256K KV 显存降至 0.299 GiB
- .phasepkt 记忆包支持 1.73s 冷恢复 128K 上下文
- 提供 llama.cpp Vulkan 补丁与原生 C++ phaseattn-compose 组合器
- 发布 PhaseGemma4/PhaseQwen4 模型与白皮书、SHA-256 校验清单

## 适用场景

- 在有限显存下运行 256K 级超长上下文推理
- 把多个冻结记忆包挂载到同一模型做跨档案合成
- 复现或检验其发表的 15 条神经记忆规律与证伪记录

## 场景标签

`推理引擎` `模型量化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: # PhaseAttn (The Physics of Intelligence: Laws I-XV) + PhaseGemma4-26B-A4B / 31B + PhaseQwen4-35B-A3B
> L17: - **NEW in v12.0 (Laws XIII-XV + 8-Page Monograph v3 + 15th Rust SHA-256 Receipt):** physics_of_intelligence_monogr
> L37:  - **3-Tier Fractal Memory Hierarchy (Law VII, `PHASEATTN_FRONTIER=512`, `PHASEATTN_MID_TIER=8192`, `PHASEATTN_MID_

## 星数曲线

```mermaid
xychart-beta
    title "jacksonjp0311-gif/phase-attn 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 33
    line [13, 32, 32]
```

2026-12-31 13 → 2027-01-02 32（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `484bb919ab35` · [字段定义](../../DATASET.md)*
