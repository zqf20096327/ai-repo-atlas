# franzmoca/ds41-gufo-extension

⭐ 20 · C++ · MIT · 推送 2026-12-06 · [GitHub](https://github.com/franzmoca/ds41-gufo-extension) · 个人维护

**在单台 AMD Strix Halo 上运行 DeepSeek-V4.1-Flash 的 Gufo 扩展**

Gufo 源码扩展：构建进 Gufo 的 OpenAI 兼容服务器与 CLI，自带 gfx1151 HIP 内核，在 128 GB 统一内存的单台 AMD Strix Halo 上运行 763B 参数、原生 1M 上下文的 DeepSeek-V4.1-Flash MoE 模型。机制包括：常驻与 SSD 专家流式两种构建、DSpark 投机解码、Engram n-gram 表按需从 SSD 读取、RAM/磁盘提示缓存、可选视觉投影器与运行时 adapter 加载。README 注明上游 Gufo 已支持该模型，此扩展保留用于实验性需求（如 adapter 或其他量化）。默认配置几乎占用整机内存，需 --expert-cache-bytes 限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单机 128 GB 统一内存运行 763B MoE 模型，支持常驻与 SSD 专家流式两种方式
- DSpark 投机解码与 prompt lookup，贪婪输出与普通解码一致
- OpenAI 兼容服务器：reasoning、原生工具调用、图像输入、并发会话
- Engram 表从 SSD 按行读取、不占模型内存，多构建可共享一张表

## 适用场景

- 在没有独立 GPU 集群的 AMD Strix Halo 机器上本地运行 DeepSeek-V4.1-Flash
- 通过 OpenAI 兼容 API 提供本地推理服务与工具调用
- 磁盘与内存受限时用专家流式加缓存上限与其他负载共享机器
- 实验 adapter、非主流量化构建等上游尚未支持的配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Run **DeepSeek-V4.1-Flash-1017**, a 763B-parameter mixture-of-experts model with a
> L13: This is a Gufo source extension: it builds into
> L21: - **A complete server.** Gufo's OpenAI-compatible text API with reasoning, native

## 星数曲线

```mermaid
xychart-beta
    title "franzmoca/ds41-gufo-extension 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 11 --> 21
    line [12, 14, 17, 18, 17, 18, 19, 20, 20]
```

2026-11-26 12 → 2026-12-25 20（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2c1cb0fc3c43` · [字段定义](../../DATASET.md)*
