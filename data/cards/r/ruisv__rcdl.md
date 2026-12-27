# ruisv/rcdl

⭐ 115 · C++ · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/ruisv/rcdl) · 组织维护 · 中文 README

**RK3588/RK3576 NPU 上的视觉、语音与大模型开发框架**

面向 Rockchip RK3588 / RK3576 板卡的 AI 开发框架，以 C++17 与 Python 提供统一 API，覆盖 28 类视觉、10 类语音任务与大模型对话、文档解析、工具调用。自研 NPU 编译器、量化工具、运行时与内核驱动（.rnpu 格式），同时兼容官方 .rknn 模型；解码（VPU）、预处理（RGA）、推理（NPU）经 dma-buf 零拷贝串联。通过 conda 源在 linux-aarch64 板上安装，要求瑞芯微 BSP 内核的 rknpu 驱动；模型发布在 Hugging Face 供下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 NPU 栈（编译器/量化/运行时/内核驱动），也可加载官方 .rknn 模型
- 36 类视觉、语音与大模型任务统一 Engine + 任务类接口
- VPU→RGA→NPU 全链路 dma-buf 零拷贝，提供 ffmpeg-rcdl 与 ROS 2 零拷贝节点
- 约 2100 个测试覆盖板上完整硬件路径，模型带实测速度与精度说明

## 适用场景

- 在 RK3588/RK3576 板上做目标检测、分割、姿态等视觉应用
- 整条语音链（唤醒词、识别、合成）在板上离线运行
- 板上跑 Qwen3.5 对话与 PaddleOCR-VL 文档解析
- RTSP 相机流到带框视频的一条命令流水线

## 场景标签

`目标检测` `文档解析` `语音合成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L2:  RK3588 / RK3576 NPU 通用 AI 开发框架：视觉 + 语音 + 大模型
> L38: - **十行代码出结果。** `Engine` 加一个任务类，检测、分割、姿态、OCR、人脸、深度、跟踪等 28 类视觉任务和 10 类语音任务开箱即用。
> L57: conda create -n rcdl -c https://mirrors.ruis.ai/conda -c conda-forge rcdl

## 星数曲线

```mermaid
xychart-beta
    title "ruisv/rcdl 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 82 --> 118
    line [85, 91, 98, 107, 112, 115]
```

2026-12-21 85 → 2026-12-27 115（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `47a7671aa6b1` · [字段定义](../../DATASET.md)*
