# SharpAI/SwiftLM

⭐ 817 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/SharpAI/SwiftLM) · 组织维护

**Apple Silicon 上的原生 Swift LLM 推理服务器，OpenAI 兼容 API**

用原生 Swift 编写的 MLX 模型推理服务器，编译为单一二进制，不依赖 Python 运行时。提供 OpenAI 兼容 API，支持 SSD 流式读取超大 MoE 模型专家层（--stream-experts）、TurboQuant KV 缓存压缩（--turbo-kv）、MTP 投机解码与 Metal 内核编译。可通过 Releases 下载预编译 tarball 或从源码构建，附带 iOS iPhone 应用（SwiftBuddy）。README 以大量基准表给出 Mac mini M6/M5 Pro 上各模型在不同上下文长度下的 tok/s、显存峰值与已知 bug 修复记录。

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

- OpenAI 兼容 API 的原生 Swift 推理服务器，编译为单一自包含二进制
- --stream-experts 从 NVMe SSD 流式读取 MoE 专家层，支持 100B+ 模型
- TurboQuant KV 缓存压缩与 MTP 投机解码
- 附带 iOS iPhone 应用 SwiftBuddy

## 适用场景

- 在 Mac（Apple Silicon）本地运行 OpenAI 兼容的 LLM 推理服务
- 在 32GB 统一内存的 Mac 上运行超出内存的 MoE 大模型
- 为 iOS 设备提供本地模型推理后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A blazingly fast, native Swift inference server that serves MLX models with a strict **OpenAI-compatible API**.
> L20: ./SwiftLM --model mlx-community/Qwen2.5-3B-Instruct-4bit --port 5413

## 星数曲线

```mermaid
xychart-beta
    title "SharpAI/SwiftLM 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 800 --> 818
    line [801, 802, 801, 804, 805, 806, 809, 810, 811, 812, 813, 811, 812, 813, 814, 815, 817, 817]
```

2026-12-02 801 → 2026-12-31 817（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `fe1978f38ad5` · [字段定义](../../DATASET.md)*
