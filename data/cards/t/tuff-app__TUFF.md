# tuff-app/TUFF

⭐ 78 · Swift · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/tuff-app/TUFF) · [官网](https://tuff-app.github.io/) · 个人维护

**Mac 专属本地 LLM 桌面应用，SSD 流式加载超大 MoE 模型**

SwiftUI 桌面应用加自研 Swift/Metal 推理引擎，在 Apple Silicon Mac 上运行 Qwen、Gemma、GPT-OSS 等模型。核心机制是 MoE 专家常驻 SSD、按 token 仅读取所需专家，使超出内存的模型可运行；稠密模型也可从磁盘流式分层。提供带附件的聊天、可开关的联网/本地文件夹搜索、模型基准测试与排行榜，以及本地 OpenAI 兼容 API 服务器和 `tuff` 命令行。仅支持 macOS 15+ 的 Apple Silicon，未公证需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MoE 专家从 SSD 流式读取，16 GB 内存可运行 111 GB 模型
- 内置本地 OpenAI 兼容 Background API 服务器
- 自研 Swift/Metal 引擎，非 MLX 或 llama.cpp
- 基准测试可测量已装模型并分享到排行榜

## 适用场景

- 在低内存 MacBook 上本地运行大型 MoE 模型聊天
- 为本地 agent 提供带 API key 的 OpenAI 兼容接口
- 测量各模型在自己 Mac 上的推理速度并分享结果

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L15: TUFF runs language models on Apple Silicon Macs. The app is SwiftUI and the
> L20: Air.** TUFF keeps a mixture-of-experts model's experts on the SSD and reads
> L60: - **Background API.** A local OpenAI-compatible server for agents and other

## 星数曲线

```mermaid
xychart-beta
    title "tuff-app/TUFF 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-29"]
    y-axis "stars" 59 --> 79
    line [61, 64, 66, 67, 68, 69, 60, 72, 73, 74, 76, 77, 78, 78]
```

2026-10-27 61 → 2026-11-29 78（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b435f5d66c4d` · [字段定义](../../DATASET.md)*
