# shinbunbun/llama-cpp-p100-patches

⭐ 68 · Nix · MIT · 推送 2026-10-27 · [GitHub](https://github.com/shinbunbun/llama-cpp-p100-patches) · 个人维护

**为 Tesla P100 上运行的 llama.cpp 提供的 43 个性能补丁集**

针对 llama.cpp 的一组补丁（43 个，基于 v0.6.0 生成），在 Tesla P100（GP100, sm_60）上开发并测量，多数补丁不限定 Pascal 硬件。提供 nix build 构建方式与 nix flake 校验，README 给出各模型 A/B 吞吐与困惑度测量结果，并以 docs/patches.md 按作用域分组说明；部分补丁默认关闭，需通过环境变量启用。补丁未提交上游，HIP 构建下部分内核被条件排除。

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

- 43 个补丁基于 llama.cpp v0.6.0 生成，nix flake check 校验零偏移应用
- 其中仅 8 个限定 Pascal 硬件，其余为内核融合、调度器等通用补丁
- README 附带 llama-bench 与 test-backend-ops 的逐项测量记录
- 通过 nix build 一条命令构建

## 适用场景

- 在 Tesla P100 上以补丁版运行 llama.cpp 推理
- 为无 DP4A 的 GP100 卡启用专用量化矩阵乘路径
- 参考补丁内注释与 docs/patches.md 查看各补丁的测量依据

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: 43 performance patches for llama.cpp,
> L148: - All 43 patches are generated against llama.cpp **`v0.6.0`**, where they
> L164:  handle. 28 `top-k-partial` is CUDA-only instead: its `__shfl_xor_sync` call

## 星数曲线

```mermaid
xychart-beta
    title "shinbunbun/llama-cpp-p100-patches 星数(近 13 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 53 --> 70
    line [56, 57, 54, 60, 62, 63, 64, 66, 67, 68, 69, 68, 68]
```

2026-10-31 56 → 2026-12-03 68（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e640cd9b0c15` · [字段定义](../../DATASET.md)*
