# kyshipit/eai-rk3588

⭐ 20 · C · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kyshipit/eai-rk3588) · 个人维护 · 中文 README

**RK3588 边缘推理平台：检测-识别-语音对话流水线**

面向 Rockchip RK3588/RK3588S 的可扩展边缘推理平台，以单个 YAML 配置驱动，多线程视频流水线结合插件化架构。内置 YOLO 与 SCRFD 模型做人员检测与人脸识别，配合本地 RKLLM 对话与 MeloTTS 语音合成，默认应用演示检测→识别→自动问候→语音对话的完整链路；视觉推理与 LLM/TTS 侧路线程解耦互不阻塞。需 vendor BSP 内核的 rknpu/MPP/RGA 驱动，缺 .rkllm 时自动回退到纯视觉模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 YAML 配置驱动，改动保存即生效无需重编译
- 多线程流水线：视觉推理与 LLM/TTS 侧路线程解耦
- 内置 YOLO/SCRFD RKNN 模型与本地 RKLLM、MeloTTS 集成
- 提供预检脚本校验配置字段与模型文件

## 适用场景

- 在 RK3588 开发板上搭建检测+人脸识别+语音交互的边缘 AI 应用
- 将平台移植到其他 RK3588/RK3588S 开发板
- 本地离线运行 LLM 对话与 TTS 语音合成

## 场景标签

`语音合成` `人脸识别` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L5: EAI-RK3588 is an extensible edge inference platform for Rockchip RK3588 / RK3588S. It is driven by a single YAML con
> L13: Inference runs on Rockchip rknpu and is common across the RK3588 / RK3588S series. The code itself does not depend 

## 星数曲线

```mermaid
xychart-beta
    title "kyshipit/eai-rk3588 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-05", "2026-12-10", "2026-12-21"]
    y-axis "stars" 19 --> 23
    line [22, 21, 20, 20]
```

2026-11-22 22 → 2026-12-21 20（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `70cfe0db2f8b` · [字段定义](../../DATASET.md)*
