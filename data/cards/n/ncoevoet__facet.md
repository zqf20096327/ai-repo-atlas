# ncoevoet/facet

⭐ 463 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/ncoevoet/facet) · [官网](https://ncoevoet.github.io/facet/) · 组织维护

**本地照片评分与精选工具：人脸识别、语义搜索、无需云端**

Facet 是一个本地运行的照片分析与精选（culling）引擎：对每张照片在 9 个维度上评分（美学质量、人脸清晰度、曝光等），检测连拍、闭眼、相似与重复照片，并通过 Web 图库浏览、筛选与整理库。支持人脸识别分组、自然语言语义搜索、AI 标签与 VLM 评价。全部在本地运行，无云端、无账号、无 API key；GPU 可选，CPU 亦可运行大部分功能，VLM 功能可指向远程 Ollama/OpenAI 兼容服务器。首次加载模型会连接 Hugging Face 等主机下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 维度评分（美学、构图、人脸质量、锐度、曝光等）+ 30+ 内容类别加权
- 连拍检测、闭眼检测、相似分组、感知哈希去重与一键 auto-cull
- 人脸识别分组、自然语言语义搜索、零样本场景标签
- CPU 可运行；NVIDIA GPU（12/16/24GB 档位）解锁 TOPIQ、SigLIP 2、VLM 标注与 AI captions

## 适用场景

- 拍摄后批量精选照片，剔除闭眼、重复和废片
- 在本地图库中用自然语言搜索照片（如"海滩日落"）
- 人脸聚类管理与智能相册整理
- 通过共享链接向客户发送选片样片

## 场景标签

`语义搜索` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L5: Facet is a local photo-analysis and culling engine. It scores each image across 9 dimensions — from aesthetic qualit
> L148: - **An NVIDIA GPU** on the `12gb`/`16gb`/`24gb` profiles unlocks the strongest models: TOPIQ, SigLIP 2, VLM taggin
> L149: - **No GPU?** Point VLM tagging, captions and critique at a remote **Ollama** or **OpenAI-compatible** server with

## 星数曲线

```mermaid
xychart-beta
    title "ncoevoet/facet 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 393 --> 469
    line [399, 404, 407, 408, 410, 413, 414, 416, 417, 421, 425, 429, 432, 434, 436, 440, 443, 445, 447, 449, 453, 457, 458, 460, 461, 463]
```

2026-11-24 399 → 2026-12-23 463（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5586390f5497` · [字段定义](../../DATASET.md)*
