# jaseyou/tela-rocm

⭐ 24 · C++ · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/jaseyou/tela-rocm) · 个人维护 · 中文 README

**面向 AMD RDNA 3/4 GPU 的视频/图像生成推理引擎社区移植**

上游 sfumato-ai/tela 的非官方 AMD ROCm/HIP 社区移植，基于 C++20/HIP 的单二进制推理引擎，跟踪上游 v0.5.23。面向持有 RDNA 3（gfx1100/gfx1150）与 RDNA 4（gfx1200/gfx1201）GPU 的用户，生成视频/图像并提供 OpenAI 兼容的 tela serve 服务。关键机制包括硬件 v_wmma W4A8/INT8 内核、零 NCCL 双 GPU DiT TP=2、PrefixStream 长视频续写与 --vram-budget 显存预算控制；README 未提供安装命令细节（窗口外提供 source/binary 安装说明），许可为 BUSL-1.1，年营收/资金低于 $1M 场景免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RDNA 3/4 原生硬件 v_wmma W4A8/INT8 内核（0 VGPR spill 路径）
- 零 NCCL 双 GPU MiniMax-H3 DiT TP=2（P2P/SDMA 激活重叠）
- 支持 RelayVSR ×2/×4、SeedVR2 7B/7B-sharp、SelfLift 3D 等放大器
- OpenAI 兼容的 tela serve，支持按请求 HTTP LoRA 切换

## 适用场景

- 在 7900 XTX / R9700 / RX 9060 XT 等 AMD GPU 上本地生成视频与图像
- 通过 OpenAI 兼容接口把生成能力接入现有工作流
- 对视频做 2×/4× 放大或 1080p 超分（RelayVSR/SeedVR2）
- 长视频分段渲染时做续写拼接并抑制画面过曝

## 场景标签

`图像生成` `视频生成` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L6:  Bare-metal C++20 / HIP inference engine for MiniMax-H3 video/audio/stills (with Spectral Tracing, 3.26× native RDNA
> L19: > **Unofficial Community Port & Licensing:** `tela-rocm` is an independent community AMD ROCm / HIP port tracking u
> L52:  - Zero-Python C++20 / HIP single binary with a self-contained ROCm compatibility layer (`native/compat/rocm/`).

## 星数曲线

```mermaid
xychart-beta
    title "jaseyou/tela-rocm 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 25
    line [5, 7, 11, 14, 16, 17, 18, 20, 22, 24]
```

2026-12-18 5 → 2026-12-27 24（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5f8fd111f232` · [字段定义](../../DATASET.md)*
