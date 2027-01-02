# everworld-games/EverWorld-Omni

⭐ 52 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/everworld-games/EverWorld-Omni) · [官网](https://everworld.games/omni/) · 组织维护 · 中文 README

**面向开发者的 33B 音视频联合生成模型：四种模式生成有声视频**

EverWorld-Omni-1.0 是从 MiniMax-H3 微调的 33B transformer 模型权重仓库，从文本、关键帧或多模态参考生成 24 fps 视频与同步 32 kHz 立体声，涵盖 T2VA、I2VA、FL2VA、REF2VA 四种模式及 Compose2VA 组合模式。提供 6 步 Turbo 蒸馏权重（宣称 7.24× 提速）、ComfyUI 单文件与 5 个工作流 JSON、GGUF 量化权重（宣称可在 16–24 GB 消费级 GPU 运行）以及 vllm-omni 服务方案，配推理 SDK、CLI 与 Gradio Studio。附权重校验脚本与基准报告；50 步 Base 权重 61.73 GiB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个 33B 模型统一四种生成模式，Compose2VA 支持零样本组合关键帧与参考
- 同步生成 32 kHz 立体声（对白、动作音、环境声）
- 提供 ComfyUI 单文件（约 19.68 GiB 剪枝 INT8）、GGUF 量化与 vllm-omni 服务多种运行形态
- 附 SHA-256 权重校验脚本与 OmniVBench/MultiRef-Compass 基准报告

## 适用场景

- 从文本或静态图生成带同步音频的视频
- 用首帧加参考图/参考音频合成指定人物开口说话的镜头
- 在 ComfyUI 中用单文件工作流做本地音视频生成
- 用 vllm-omni 部署 33B 模型对外提供生成服务

## 场景标签

`视频生成` `多模态` · 领域:内容生成

## 证据(README 行号)

> L48: **EverWorld-Omni-1.0** is our first step in scaling video generation toward an open, real-time interactive world mo
> L82: - **Compose2VA combines keyframes and references.** Set the opening frame or both endpoints. Add a cast photo, moti
> L93: |**EverWorld-Omni-1.0** 50-step Base · unified backbone|33B dense 15 shards · 61.73 GiB|Compose2VA + text / first f

## 星数曲线

```mermaid
xychart-beta
    title "everworld-games/EverWorld-Omni 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 53
    line [12, 24, 25, 39, 47, 50, 50]
```

2026-12-25 12 → 2027-01-02 50（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0d96b247f0f5` · [字段定义](../../DATASET.md)*
