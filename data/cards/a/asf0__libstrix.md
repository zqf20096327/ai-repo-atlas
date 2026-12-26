# asf0/libstrix

⭐ 31 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/asf0/libstrix) · [官网](https://asf0.dev/libstrix/) · 个人维护

**面向 AMD Strix Halo 的 vLLM 提速插件与 Docker 部署方案**

libstrix 通过 vLLM 的 general_plugins 机制为 gfx1151（AMD Strix Halo）替换 HIP 内核，并提供可选的 XDNA2 NPU prefill 路径，无需修改 vLLM 源码；内核仅匹配编译时的几何形状，未覆盖的形状回落 vLLM 原生路径。README 给出单条 docker compose 命令在 OpenAI 兼容 API 后部署十余个模型，附基准表、宿主机内核参数/BIOS 设置、从源码构建步骤（需 ROCm hipcc、CMake 等）与测试基准脚本。仅限 gfx1151 APU 环境使用。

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

- 通过 vLLM 插件入口替换 HIP 内核，无需修改 vLLM 源码
- 可选 XDNA2 NPU prefill 路径，降低长提示 TTFT
- 一条 docker compose 命令部署多模型，暴露 OpenAI 兼容 API
- 附内核级基准、KLD/GSM8K 一致性检查与 A/B 切换开关

## 适用场景

- 在 Strix Halo 设备上本地跑量化 LLM 推理服务
- 长上下文场景下用 NPU prefill 缩短首 token 延迟
- 按内核开关做 A/B 基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: **Fast vLLM on AMD Strix Halo** (Ryzen AI Max, Radeon 8060S, gfx1151).
> L19: prefill path into vLLM through a plugin with no vLLM source edits. Each kernel
> L100: Installing registers the `strix` `vllm.general_plugins` entry point (active only

## 星数曲线

```mermaid
xychart-beta
    title "asf0/libstrix 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26"]
    y-axis "stars" 23 --> 32
    line [24, 25, 27, 28, 29, 31, 31]
```

2026-11-27 24 → 2026-12-26 31（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b308c0b75a46` · [字段定义](../../DATASET.md)*
