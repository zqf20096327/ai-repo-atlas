# SharpAI/SwiftLM

⭐ 812 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SharpAI/SwiftLM) · 组织维护

**Apple Silicon 原生 Swift MLX 推理服务器，OpenAI 兼容 API**

以单一二进制发布的 Swift 原生推理服务器，运行 MLX 格式模型并通过 OpenAI 兼容 API 对外服务，无 Python 运行时依赖。针对超大 MoE 模型提供 --stream-experts 从 NVMe SSD 直接流式读取专家层，提供 --turbo-kv KV 缓存压缩与 MTP 投机解码选项。README 附带 Mac mini M6 32GB 与 M5 Pro 64GB 的多组吞吐/显存基准数据及修复记录。支持 macOS 预编译二进制与源码构建，另含 iOS iPhone 应用（SwiftBuddy）。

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

- OpenAI 兼容 API 的本地 MLX 模型推理服务器，编译为单一二进制
- --stream-experts 支持 100B+ MoE 模型从 SSD 流式读取专家层
- TurboQuant KV 缓存压缩与 MTP 投机解码选项
- 附带 M6/M5 硬件基准脚本与复现命令

## 适用场景

- 在 Apple Silicon Mac 上本地部署兼容 OpenAI API 的模型服务
- 在 32GB 统一内存设备上运行超大 MoE 模型
- 为 iOS 设备提供端侧模型推理（SwiftBuddy 应用）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A blazingly fast, native Swift inference server that serves MLX models with a strict **OpenAI-compatible API**.
> L20: ./SwiftLM --model mlx-community/Qwen2.5-3B-Instruct-4bit --port 5413
> L46: *(Add `--stream-experts` when running oversized MoE models to bypass macOS virtual memory swapping and stream exper

## 星数曲线

```mermaid
xychart-beta
    title "SharpAI/SwiftLM 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 800 --> 814
    line [801, 802, 803, 802, 801, 802, 801, 804, 805, 806, 809, 810, 811, 812, 813, 811, 811]
```

2026-11-19 801 → 2026-12-18 811（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `bc1f9abdd4dd` · [字段定义](../../DATASET.md)*
