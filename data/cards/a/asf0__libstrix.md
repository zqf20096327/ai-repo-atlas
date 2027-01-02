# asf0/libstrix

⭐ 32 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/asf0/libstrix) · [官网](https://asf0.dev/libstrix/) · 个人维护

**让 vLLM 在 AMD Strix Halo APU 上本地跑 LLM 的加速插件与配方集**

面向 AMD Strix Halo（gfx1151）APU 的 vLLM 加速方案：通过 vllm.general_plugins 插件机制替换 HIP 内核并接入可选 XDNA2 NPU prefill，不改动 vLLM 源码；内核按编译几何校验形状，未覆盖形状回落 vLLM 原路径。提供 34 个 docker compose 配方，经 OpenAI 兼容 API 服务多款模型，附带内核级与模型级基准/校验脚本。需 gfx1151 APU 与 ROCm 环境；主机需一次性调整 GTT 内存上限与 BIOS 设置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 vllm.general_plugins 插件接入，无需修改 vLLM 源码
- 可选 XDNA2 NPU prefill 路径，覆盖 9 个 NPU 家族
- 34 个 docker compose 配方，OpenAI 兼容 API 服务
- 附带 KLD/GSM8K 等质量校验与受内存保护的基准脚本

## 适用场景

- 在 Strix Halo APU 上本地部署大模型推理服务
- 为 64K 长上下文 prefill 场景做内核级加速
- 对 vLLM 内核做 A/B 对比与吞吐基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Fast vLLM on AMD Strix Halo** (Ryzen AI Max, Radeon 8060S, gfx1151).
> L19: prefill path into vLLM through a plugin with no vLLM source edits. Each kernel
> L102: Installing registers the `strix` `vllm.general_plugins` entry point (active only

## 星数曲线

```mermaid
xychart-beta
    title "asf0/libstrix 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2027-01-02"]
    y-axis "stars" 23 --> 32
    line [24, 25, 27, 28, 29, 31, 31]
```

2026-12-03 24 → 2027-01-02 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0bd13545e9cd` · [字段定义](../../DATASET.md)*
