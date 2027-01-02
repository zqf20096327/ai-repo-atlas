# wplyu/1catRT4IBMAC922

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/wplyu/1catRT4IBMAC922) · 个人维护 · 中文 README

**在 IBM AC922 上以 TP3 部署 Qwen4-35B 的推理引擎分支**

1CatRT 的 AC922 分支（基于上游 2.0.0 + 一个合并提交），把 RadixArk/Qwen4-35B-A3B-NVFP4 在 POWER9 + 3×V100 NVLink2 机器上部署为 512k 上下文、int8 KV、MTP-5 的 LAN 服务端点。分支新增 DCP=3 非 2 的幂内核路径、不均 q head 补齐与查表头映射、预算修正等引擎改动，并提供 systemd 生产 wrapper、双实例部署脚本、bench/verify/profiler 工具与部署说明书 MANUAL.md。README 列出参数上限、显存余量、冷启动盘速等边界。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TP3 + DCP=3 KV 去复制，40/40 层 MoE 常驻 VRAM
- 双 TP3 实例跑满六卡（两个端点、8 并发流）
- 提供 bench/verify/greedy 参考集等验收与调优工具链
- AC922 新增文档与脚本可按 MIT 使用，整体随上游 Apache-2.0

## 适用场景

- 在 POWER9 + V100 的 AC922 服务器上部署大模型推理端点
- 需要 512k 长上下文与 int8 KV 的 LAN 服务
- 按 MANUAL.md 从零复现并做吞吐验收

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: **English (short)**: a 1CatRT fork that serves
> L20: 1CatRT 把 `RadixArk/Qwen4-35B-A3B-NVFP4` 部署为
> L21: **512k 上下文 / int8 KV / MTP 5 步 / LAN 服务**的生产端点：**TP3 + DCP=3（KV 去复制）**，

## 星数曲线

```mermaid
xychart-beta
    title "wplyu/1catRT4IBMAC922 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6caa912cbde7` · [字段定义](../../DATASET.md)*
