# shinbunbun/llama-cpp-p100-patches

⭐ 74 · Nix · MIT · 推送 2026-12-09 · [GitHub](https://github.com/shinbunbun/llama-cpp-p100-patches) · 个人维护 · 中文 README

**针对 Tesla P100 调优的 39 个 llama.cpp 性能补丁集**

一组针对 llama.cpp 的 41 个补丁，在 Tesla P100（GP100，sm_60）上开发并实测；其中仅 7 个受限于 Pascal 时代硬件，其余为通用的内核融合、索引算术修正、调度器补丁等。补丁按 llama.cpp v1.1.0 生成，通过 nix flake 构建并提供 nix flake check 验证补丁适用性。每个补丁附有测量数据，docs/patches.md 按作用域分组；部分补丁默认关闭，需环境变量启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 41 个补丁对 llama.cpp v1.1.0 零 fuzz 零 offset 适用，nix flake check 验证
- 在 P100 上实测：9B 密集模型 +76.8%、MoE 模型 +79.9% 解码吞吐
- 仅 7 个补丁限定 Pascal 硬件，其余为跨 GPU 通用改动
- 每个补丁附带测量数据与被拒绝方案的记录

## 适用场景

- 在 Tesla P100 上运行 llama.cpp 并提升量化推理吞吐
- 复用非硬件限定的通用内核融合与调度器补丁
- 参考带测量记录的补丁方法进行 llama.cpp 性能调优

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: 39 performance patches for llama.cpp,
> L175: - All 41 patches are generated against llama.cpp **`v1.1.0`**, where they

## 星数曲线

```mermaid
xychart-beta
    title "shinbunbun/llama-cpp-p100-patches 星数(近 12 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 63 --> 75
    line [64, 66, 67, 68, 69, 68, 69, 70, 71, 72, 73, 74]
```

2026-11-18 64 → 2026-12-17 74（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1fca16c7fbfe` · [字段定义](../../DATASET.md)*
