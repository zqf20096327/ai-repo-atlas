# hp6590728-beep/polaris-8gb-moe

⭐ 3 · PowerShell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/hp6590728-beep/polaris-8gb-moe) · 个人维护

**在 8GB Polaris GPU 上跑 Qwen3.6-35B MoE 的完整调优记录**

一份可复现的技术记录文档，内容为将 Qwen3.6-35B-A3B（19 GB GGUF）在 RX 590 GME 8 GB 显卡上以 llama.cpp Vulkan 后端运行的方法：专家级 CPU offload、token embedding 迁移到 CPU、MTP 投机解码、自定义混合精度量化（专家 q2_K）等三项核心手段，附基准测试数据、PowerShell 启动脚本、llama.cpp 补丁与量化配方。面向持有 ROCm 已停止支持的 RX 470/480/570/580/590 显卡的用户。注意依赖 llama.cpp 特定 commit 与 flags，版本变动需自行核对。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RX 590 8GB 上 Q4_K_M 量化实现 22.5 tok/s decode、MIX2 24.87 tok/s 的实测记录
- 专家级 offload（-cmoe/-ncmoe）+ --moe-cache-mib 固定缓存分页机制
- 自定义混合精度量化配方：19.13 GB 压至 11.21 GB，附 pitfalls 文档
- Qwen4-35B-A3B 运行基线，含视觉塔与 Vulkan fp32 补丁说明

## 适用场景

- 我手上有 RX 470/480/570/580/590，想在本地跑大参数 MoE 模型
- 参考别人的 offload 与量化参数来调优自己的低显存推理配置
- 复现基准测试流程，验证不同 cache/ubatch 组合的吞吐差异

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: **Reigniting old hardware — a 35B-parameter MoE language model at 24.3 tok/s on a 2018 AMD Polaris GPU, 22.5 tok/s o
> L7: Ember is a complete, reproducible record of squeezing Qwen3.6-35B-A3B onto an RX 590 GME (8 GB, 256 GB/s) using a se
> L11: If you own an RX 470 / 480 / 570 / 580 / 590, this is for you. Those cards were dropped from ROCm in v5.x and are i

## 星数曲线

```mermaid
xychart-beta
    title "hp6590728-beep/polaris-8gb-moe 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `de438c2a6671` · [字段定义](../../DATASET.md)*
