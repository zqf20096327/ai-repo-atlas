# SharpAI/SwiftLM

⭐ 817 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/SharpAI/SwiftLM) · 组织维护

**Apple Silicon 上的原生 Swift MLX 推理服务器，兼容 OpenAI API**

用 Swift 编写的本地推理服务器，加载 MLX 格式模型并通过 OpenAI 兼容 API 对外提供服务，编译为单一二进制，无 Python 运行时依赖。支持 --stream-experts 从 NVMe SSD 流式读取超大 MoE 模型的专家层、--turbo-kv KV 缓存压缩、--mtp 投机解码与 --ctx-size 上下文配置。提供预编译二进制下载与源码构建两条路径，另含 iOS 应用（SwiftBuddy）与 macOS 演示。仅面向 Apple Silicon（macOS/iOS）。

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

- OpenAI 兼容 API 的原生 Swift 推理服务器，编译为自包含单二进制
- SSD 流式加载（--stream-experts）支持 100B+ MoE 模型
- TurboQuant KV 缓存压缩与 MTP 投机解码选项
- 提供基准测试脚本与多份性能数据表（M5 Pro/M6/M1 Ultra）

## 适用场景

- 在 Mac 上用 OpenAI 兼容 API 本地运行 MLX 模型
- 内存不足时从 SSD 流式运行超大 MoE 模型
- 为 iOS 端设备端推理提供后端服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A blazingly fast, native Swift inference server that serves MLX models with a strict **OpenAI-compatible API**.
> L20: ./SwiftLM --model mlx-community/Qwen2.5-3B-Instruct-4bit --port 5413

## 星数曲线

```mermaid
xychart-beta
    title "SharpAI/SwiftLM 星数(近 17 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 800 --> 818
    line [802, 801, 804, 805, 806, 809, 810, 811, 812, 813, 811, 812, 813, 814, 815, 817, 817]
```

2026-12-03 802 → 2027-01-01 817（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `20cb5b1e6c3c` · [字段定义](../../DATASET.md)*
