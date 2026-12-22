# SharpAI/SwiftLM

⭐ 814 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/SharpAI/SwiftLM) · 组织维护

**为 Apple Silicon 用户提供原生 Swift 的 MLX 模型推理服务**

以单个二进制发布的原生 Swift 推理服务器，运行 MLX 格式模型并暴露 OpenAI 兼容 API；不经 Python 运行时，预编译包内捆绑 mlx.metallib。支持 --stream-experts 从 NVMe SSD 流式读取超大 MoE 模型的专家层，提供 TurboQuant KV 缓存压缩（--turbo-kv）与 MTP 投机解码（--mtp），带 macOS 演示与 iOS 应用。README 用大量基准表给出不同 Apple Silicon 机型上的吞吐、TTFT 与显存占用数据，并注明部分历史测量结果曾出错后已修正；仅面向 Apple Silicon 硬件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API，单二进制发布，无需 Python 运行时
- --stream-experts 从 SSD 流式读取 100B+ MoE 模型专家层
- --turbo-kv KV 缓存压缩与 --mtp 投机解码
- 提供预编译二进制、源码构建脚本与 iOS 应用

## 适用场景

- 在 Mac 上通过 OpenAI 兼容接口本地运行 MLX 模型
- 在内存有限的 Apple Silicon 机器上用 SSD 流式跑超大 MoE 模型
- 在 iPhone 上本地运行 LLM

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A blazingly fast, native Swift inference server that serves MLX models with a strict **OpenAI-compatible API**.
> L20: ./SwiftLM --model mlx-community/Qwen2.5-3B-Instruct-4bit --port 5413
> L46: *(Add `--stream-experts` when running oversized MoE models to bypass macOS virtual memory swapping and stream exper

## 星数曲线

```mermaid
xychart-beta
    title "SharpAI/SwiftLM 星数(近 19 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 800 --> 815
    line [802, 803, 802, 801, 802, 801, 804, 805, 806, 809, 810, 811, 812, 813, 811, 812, 813, 814, 814]
```

2026-11-23 802 → 2026-12-22 814（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8a11ae11f558` · [字段定义](../../DATASET.md)*
