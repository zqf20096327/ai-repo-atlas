# genesisinteractive/LiveTalk-Unity

⭐ 56 · C# · MIT · 推送 2026-10-25 · [GitHub](https://github.com/genesisinteractive/LiveTalk-Unity) · 组织维护

**Unity 开发者的端侧数字人库：照片+文本生成语音口型视频**

面向 Unity 的端侧 talking head 生成系统，将 LivePortrait（表情/头部驱动）、MuseTalk（实时唇形同步）与 Qwen3-TTS（语音设计/克隆）整合为单一 C# API。PyTorch 模型导出为 ONNX 并针对 CoreML 调优，通过 ONNX Runtime 在设备本地推理。以 Avatar/Voice/Character 三个实体管理资产，按内容哈希去重构建，支持语音与帧缓存、四种内存加载策略。要求 Unity 6000.0.46f1+，权重需另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LivePortrait + MuseTalk + Qwen3-TTS 三模型统一 API，端侧本地推理
- 模型导出 ONNX 并针对 CoreML 调优，Windows/Linux 走 CUDA/WebGPU/CPU
- Avatar/Voice/Character 三实体分离，内容哈希去重与语音/帧缓存
- 语音设计与录音克隆两种声线来源，支持 7 种表情驱动

## 适用场景

- 在 Unity 游戏/应用中加入会说话的数字人角色
- 用一张肖像照生成唇形同步的表情视频流
- 从文字描述或录音片段创建可复用的自定义语音

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: On-device talking-head characters for Unity. Give it a portrait and a line of
> L7: LiveTalk combines three models behind one API:
> L13: |**Qwen3-TTS**|Designs a speaker from a description, or clones one from a recording, and speaks|Qwen3-TTS-Unity|

## 星数曲线

```mermaid
xychart-beta
    title "genesisinteractive/LiveTalk-Unity 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-04"]
    y-axis "stars" 52 --> 57
    line [54, 53, 55, 56, 56]
```

2026-11-01 54 → 2026-12-04 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `f63d1a9bf654` · [字段定义](../../DATASET.md)*
