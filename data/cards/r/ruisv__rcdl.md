# ruisv/rcdl

⭐ 112 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ruisv/rcdl) · 组织维护 · 中文 README

**Rockchip RK3588/RK3576 NPU 上的视觉/语音/大模型开发框架**

面向 Rockchip RK3588/RK3576 板卡的 C++17 与 Python 双 API 框架：把 VPU 硬件编解码、RGA 预处理、NPU 推理与后处理串成 dma-buf 零拷贝流水线。内置自研 NPU 编译器、量化工具、运行时与内核驱动，可从 ONNX 编译 .rnpu，也能加载官方 .rknn。提供 36 类任务（28 类视觉、10 类语音）的任务类封装与 LLM 推理引擎，带 OpenAI 兼容服务和 ROS 2 节点。仅支持 Linux aarch64 与瑞芯微 BSP 内核（rknpu 驱动 0.9.x）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 NPU 栈：编译器、量化工具、运行时、内核驱动开源，不依赖 librknnrt/rknn-toolkit2
- 36 类视觉/语音任务开箱即用，含检测、分割、OCR、ASR、TTS、唤醒词
- LLM 在 NPU 运行：Qwen3.5 对话/看图/工具调用、PaddleOCR-VL 文档解析，带 OpenAI 兼容服务
- VPU→RGA→NPU 全链路 dma-buf 零拷贝，提供 ffmpeg-rcdl 与 ROS 2 生命周期节点集成

## 适用场景

- 在 RK3588 板上部署实时目标检测/分割视频流水线
- 板上离线语音助手（唤醒词+识别+合成）
- 整页文档解析并输出 Markdown
- RTSP 相机流直接进 NPU 检测并编码输出

## 场景标签

`推理引擎` `目标检测` `文档解析` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L1: RCDL — RK3588 / RK3576 NPU 通用 AI 开发框架：视觉 + 语音 + 大模型
> L36: - **自研 NPU 栈，自主可控。** 从 ONNX 到上板运行，编译器、量化工具、运行时和内核驱动都是 RCDL 自己的，全部开源，不需要 librknnrt、rknn-toolkit2 或瑞芯微的头文件（总览）。注册表里的每
> L53: 在板子上（linux-aarch64），从我们的 conda 源一条命令装好：

## 星数曲线

```mermaid
xychart-beta
    title "ruisv/rcdl 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 83 --> 114
    line [85, 91, 98, 107, 112]
```

2026-12-21 85 → 2026-12-26 112（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `091ebbc34f95` · [字段定义](../../DATASET.md)*
