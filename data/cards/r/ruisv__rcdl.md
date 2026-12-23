# ruisv/rcdl

⭐ 91 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/ruisv/rcdl) · 组织维护 · 中文 README

**RK3588 NPU 上的 C++/Python 通用 AI 开发框架**

面向 Rockchip RK3588/RK3576/RK356x 板卡的 AI 开发框架，覆盖 36 类视觉、语音与大模型任务，统一 C++17 与 Python API，串起 VPU 硬件编解码、RGA 硬件预处理与 NPU 推理的零拷贝流水线。自带开源 NPU 编译器、量化工具、运行时与内核驱动（.rnpu 格式），同时兼容官方 .rknn 模型；LLM 推理在 NPU 三核上，并提供 OpenAI 兼容服务、ROS 2 节点与 ffmpeg-rcdl 扩展。仅支持 Linux aarch64 与瑞芯微 BSP 内核。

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

- 自研 NPU 栈：编译器、量化工具、运行时、内核驱动全部开源，官方 .rknn 也可加载
- 36 类任务开箱即用：28 类视觉 + 10 类语音任务用 Engine + 任务类统一调用
- LLM 在 NPU 三核上运行：Qwen3.5 对话/看图/工具调用、PaddleOCR-VL 文档解析
- dma-buf 零拷贝流水线，提供 ROS 2 生命周期节点与 ffmpeg-rcdl 扩展

## 适用场景

- 在 RK3588 开发板上部署检测、分割、OCR 等视觉应用
- 板端跑大模型对话、看图与 agent 工具调用
- 搭建板载语音助手（唤醒词、识别、合成全链路）
- 构建 RTSP 相机到检测输出的低延迟视频流水线

## 场景标签

`语音 Agent` `文档解析` `目标检测` · 领域:对话与助手

## 证据(README 行号)

> L1: RCDL — RK3588 NPU 通用 AI 开发框架：视觉 + 语音 + 大模型
> L3: 统一的 C++ / Python API：VPU 硬件编解码 → RGA 硬件预处理 → NPU 推理 → 后处理，整条链路零拷贝。
> L5:  NPU 这一层是自研的：编译器、量化工具、运行时、内核驱动，全部开源；官方 <code>.rknn</code> 也能直接加载。

## 星数曲线

```mermaid
xychart-beta
    title "ruisv/rcdl 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 84 --> 92
    line [85, 91]
```

2026-12-21 85 → 2026-12-23 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7b2e7f9a80c4` · [字段定义](../../DATASET.md)*
