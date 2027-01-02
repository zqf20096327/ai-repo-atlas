# inclusionAI/GroovaMusic

⭐ 124 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/inclusionAI/GroovaMusic) · [官网](https://www.inclusion-ai.org/GroovaMusic/) · 组织维护 · 中文 README

**音乐生成 agent：文本/图像转为完整歌曲，发布其 Producer 推理代码**

由 Composer 与 Producer 组成的端到端音乐生成 agent：Composer 将多模态输入（文本、图像）翻译为结构化音乐条件，Producer 从风格提示与结构化歌词合成音频。本次发布 Producer 的推理代码与预训练权重，输出 48 kHz 立体声完整歌曲，支持 SGLang 后端加速、分块流式解码与可选 ABC 记谱的符号规划（--cot）。面向研究人员与音乐创作者，提供示例推理命令；Composer 未随本仓库发布，需用户自行提供风格提示与歌词。许可仅限非商业学术研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Producer 自回归模型基于连续音乐表示，逐 patch 生成完整歌曲
- 支持 --cot 先生成 ABC 记谱分数再合成音频的符号规划
- --backend sglang 可切换 SGLang 推理后端加速
- --streaming 分块解码并追加写入同一 WAV 文件

## 适用场景

- 从风格提示与歌词生成 48 kHz 立体声完整歌曲
- 对音乐生成模型做学术研究与复现实验
- 生成中文民谣等风格的歌曲示例（README 附带演示）

## 场景标签

 · 领域:音频/音乐生成

## 证据(README 行号)

> L12: GroovaMusic is an end-to-end music generation agent that transforms multimodal user requests (text, images, or both
> L14: We release the inference code and pretrained weights for **Producer**, an autoregressive model that operates on con

## 星数曲线

```mermaid
xychart-beta
    title "inclusionAI/GroovaMusic 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 123 --> 125
    line [124, 124]
```

2027-01-01 124 → 2027-01-02 124（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `30a861048539` · [字段定义](../../DATASET.md)*
