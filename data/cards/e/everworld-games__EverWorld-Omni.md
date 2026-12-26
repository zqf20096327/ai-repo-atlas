# everworld-games/EverWorld-Omni

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/everworld-games/EverWorld-Omni) · [官网](https://everworld.games/omni/) · 组织维护 · 中文 README

**33B 统一多模态视频生成模型：四种输入模式一次生成音画同步视频**

基于 MiniMax-H3 微调的 33B 开源视频基础模型，单一 backbone 覆盖文本、首帧、首尾帧、多模态参考四种生成模式（T2VA/I2VA/FL2VA/REF2VA），一次生成 24 fps 视频与 32 kHz 立体声。权重受 MiniMax H3 Community License 约束且限定可用地域（排除欧盟/英国/韩国/美国），SDK 与脚本为 Apache-2.0。提供推理 SDK、everworld-omni CLI、Gradio 界面、Diffusers 权重、ComfyUI 单文件（bf16/fp8_scaled/int8_convrot）与 4 个工作流，另有 6 步 Turbo 版本、LoRA 训练脚本与权重校验工具。磁盘占用约 49.5 GiB（Turbo INT8）至 134 GiB（Diffusers checkpoint）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 33B backbone 覆盖 T2VA、I2VA、FL2VA、REF2VA 四种生成模式
- 一次生成 24 fps 视频与同步 32 kHz 立体声
- 提供 6 步 Turbo 版本与 ComfyUI 单文件权重及 4 个工作流 JSON
- 附权重校验脚本（含 --sha256 全量校验）与 LoRA 训练脚本

## 适用场景

- 从文本或首帧生成带对白、音效与音乐的音画同步视频
- 用多模态参考控制角色与声音来源的视频生成
- 在 ComfyUI 中以 6 步 Turbo 做快速首渲染
- 基于 LoRA 训练脚本微调自有风格

## 场景标签

`视频生成` `多模态` `微调` · 领域:内容生成

## 证据(README 行号)

> L5: Start with text, a first frame, a pair of keyframes or multimodal references. One 33B model generates the visuals, d
> L57: EverWorld-Omni-1.0 is an all-in-one open multimodal video foundation model. A single 33B transformer, fine-tuned fr
> L71: |**EverWorld-Omni-1.0** 50-step Base · unified backbone|33B dense 15 shards · 61.73 GiB|Text / first frame / keyfra

## 星数曲线

```mermaid
xychart-beta
    title "everworld-games/EverWorld-Omni 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 11 --> 25
    line [12, 24]
```

2026-12-25 12 → 2026-12-26 24（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `77388109ecb7` · [字段定义](../../DATASET.md)*
