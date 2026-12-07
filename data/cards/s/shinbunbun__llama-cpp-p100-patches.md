# shinbunbun/llama-cpp-p100-patches

⭐ 71 · Nix · MIT · 推送 2026-12-06 · [GitHub](https://github.com/shinbunbun/llama-cpp-p100-patches) · 个人维护

**为 Tesla P100 等 sm_60 GPU 提升 llama.cpp 推理性能的补丁集**

针对 llama.cpp 的 39 个性能补丁，在 Tesla P100（GP100，sm_60）上开发并逐项测量；其中 7 个限定 Pascal 世代硬件，其余为通用内核融合、调度器、采样器路径等改动，部分默认关闭、经环境变量启用。补丁按 v1.1.0 生成，nix flake 校验零偏移应用；README 逐版本记录 rebase 前后的吞吐、困惑度与长上下文召回测量。未提交上游，适用范围以测量数据为准。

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

- 39 个补丁，全部逐项附带测量数据
- 7 个补丁限定 Pascal（无 DP4A）硬件，其余不限硬件
- nix flake 一条命令构建并校验补丁零偏移应用
- 针对长上下文 MoE 的补丁组（32–47）经环境变量默认关闭

## 适用场景

- 在 Tesla P100 上运行 llama.cpp 时应用性能补丁
- 在无 DP4A 的 sm_60 GPU 上加速量化矩阵乘
- 参考逐补丁测量数据评估是否引入特定改动

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: 39 performance patches for llama.cpp,
> L17: **But only 7 of the 39 are gated to Pascal-era hardware.** One more changes an

## 星数曲线

```mermaid
xychart-beta
    title "shinbunbun/llama-cpp-p100-patches 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-22", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 53 --> 72
    line [54, 60, 62, 63, 64, 66, 67, 68, 69, 68, 69, 70, 71]
```

2026-11-07 54 → 2026-12-07 71（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d6b811c26faa` · [字段定义](../../DATASET.md)*
