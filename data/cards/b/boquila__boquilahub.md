# boquila/boquilahub

⭐ 233 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/boquila/boquilahub) · [官网](https://boquila.org/hub) · 个人维护

**跨平台运行 AI 模型监测保护自然的桌面/服务器应用**

BoquilaHUB 是一个跨平台应用，用于运行 AI 模型监测和保护自然。提供 GUI、TUI 与 CLI 三种形态，可处理图像、视频、直播流和音频文件；支持部署与调用 REST API，同一二进制可用于 IoT 设备、桌面工作流或多 GPU 服务器。模型从官网下载，也可移植自有模型；支持 CPU、NVIDIA CUDA、WebGPU 与局域网远程推理四种运行时。Windows/Linux/macOS 提供预编译二进制，也可用 Rust 从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持图像、视频、直播流与音频文件的 AI 推理
- GUI、TUI 和 CLI 三种使用形态
- CPU/CUDA/WebGPU/远程 REST API 四种运行时
- 同一二进制覆盖 IoT、桌面到多 GPU 服务器场景

## 适用场景

- 用相机陷阱图像/视频做生物多样性监测
- 部署 REST API 服务化处理自然监测数据
- 在无 GPU 设备上用 CPU 或 WebGPU 运行推理
- 在本地网络内通过远程 BoquilaHUB 会话调用推理

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Cross-platform app to run AI models to monitor and protect nature.
> L15: - Run AIs to process image, video, live feed or audio files

## 星数曲线

```mermaid
xychart-beta
    title "boquila/boquilahub 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-17", "2026-12-28", "2027-01-02"]
    y-axis "stars" 231 --> 234
    line [233, 232, 233, 233]
```

2026-12-04 233 → 2027-01-02 233（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e0d88d014e9c` · [字段定义](../../DATASET.md)*
