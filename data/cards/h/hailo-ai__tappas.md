# hailo-ai/tappas

⭐ 205 · C++ · LGPL-2.1 · 推送 2026-12-08 · [GitHub](https://github.com/hailo-ai/tappas) · [官网](http://hailo.ai/) · 组织维护

**为使用 Hailo 硬件的系统提供视频 AI 流水线构建基础设施**

TAPPAS 是 Hailo 面向视频处理的流水线基础设施，提供 GStreamer 元素、后处理组件、裁剪器与预训练 AI 任务实现，用于在 Hailo-8/Hailo-10H 设备上构建应用。README 说明其定位为应用构建基础设施与系统集成的参考实现，包含单流目标检测示例应用。安装支持 Hailo SW Suite、手动安装、Yocto 与 Raspberry Pi 5 四种途径，需 HailoRT 运行时与 PCIe 驱动；v5.6.0 起移除部分组件，Hailo-15 另行发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-2.1 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供基于 GStreamer 的视频处理流水线元素（counter、overlay、muxer 等）
- 包含多种后处理实现（yolo、scrfd、classification、yolov8pose 等）
- 支持 Ubuntu x86/aarch64、Yocto 与 Raspberry Pi 5 安装
- 附带单流目标检测示例应用与交叉编译工具

## 适用场景

- 在 Hailo-8/10H 设备上搭建视频目标检测应用
- 为客户应用提供可微调的参考流水线起点
- 嵌入式场景下通过 Yocto 集成 Hailo 推理流水线

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L81: TAPPAS is Hailo's infrastructure for building applications, implementing pipeline elements and
> L90: * Simplifying integration with Hailo’s runtime SW stack
> L146: TAPPAS includes a `single-stream object detection pipeline <apps/detection/README.rst>`_ built on top of GStreamer

## 星数曲线

```mermaid
xychart-beta
    title "hailo-ai/tappas 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 204 --> 206
    line [205, 205]
```

2026-11-24 205 → 2026-12-23 205（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a672dbd21009` · [字段定义](../../DATASET.md)*
