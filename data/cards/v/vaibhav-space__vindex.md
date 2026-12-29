# vaibhav-space/vindex

⭐ 22 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/vaibhav-space/vindex) · [官网](https://vaibhav-space.github.io/vindex/) · 个人维护

**把视频编译成结构化知识工件供 AI Agent 复用的本地 SDK/CLI**

本地优先的 Python SDK、CLI 与 REST API：通过多模态提取管线（场景检测、ASR、OCR、VLM 字幕）把视频处理为带版本化 Pydantic schema 的 JSON 与 Markdown 工件，输出字节级可复现，下游系统无需再读取原始视频。全部推理在本机运行，无 API key、无云依赖；默认路径为 Apple Silicon（MLX），Linux 可用 CPU 推理并经 llama.cpp 插件支持 NVIDIA GPU；每个提取阶段可通过插件接口替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次编译产出 visual_memory.json/md、timeline、scene_index、asr、ocr 等版本化工件
-  faster-whisper/PaddleOCR-VL/Qwen2-VL 等模型本地运行，无需 API key
- 各提取阶段为可替换插件，模型或运行时可独立更换
- 提供 CLI、Python SDK 与带 OpenAPI 文档的 REST API

## 适用场景

- 给 AI 编码 Agent 喂编译好的 Markdown 而非原始视频
- 把视频库索引为纯 JSON 做搜索与 diff
- 为视频 RAG 管线直接导入 JSON 工件
- 从讲座录像提取每张幻灯片 OCR 文本与带时间戳的语音

## 场景标签

`图像视频处理` `语音识别` `OCR` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L14: `vindex` is a local-first, open-source Python SDK, CLI, and REST API that processes any video file through a modula
> L92: |**Speech Recognition**|faster-whisper (medium, 769M params)|CTranslate2-based; 99 languages; auto language detecti
> L114: > **Linux support:** The pipeline runs on Linux with CPU-based inference. Replace `mlx-vlm` with a `llama.cpp` run

## 星数曲线

```mermaid
xychart-beta
    title "vaibhav-space/vindex 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-27", "2026-12-29"]
    y-axis "stars" 19 --> 23
    line [20, 21, 22, 22]
```

2026-11-30 20 → 2026-12-29 22（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `441e3a74d50b` · [字段定义](../../DATASET.md)*
