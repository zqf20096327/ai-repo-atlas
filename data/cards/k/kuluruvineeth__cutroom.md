# kuluruvineeth/cutroom

⭐ 10 · Swift · 推送 2026-07-22 · [GitHub](https://github.com/kuluruvineeth/cutroom) · [官网](https://www.youtube.com/playlist?list=PLbisyYSjjFfI) · 个人维护

**内置 AI agent 的 macOS 原生多轨视频剪辑器**

原生 macOS 视频剪辑应用，内含 AI agent：可按传统方式在多轨时间线上手动剪辑，也可用自然语言描述需求，由 agent 检索镜头、生成字幕、配乐并在完成任务前渲染画面自检。AI 功能依赖 Convex 后端（认证、积分、生成、agent），并接入 Clerk、fal、Stripe 服务；本地通过 git clone 后 swift build/swift run 运行。非 AI 功能包括多轨波纹剪辑、音视频链接、关键帧动画、Final Cut Pro XML 导出与自包含工程包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言驱动的剪辑 agent，执行时间线工具调用并流式输出推理过程
- 设备端视觉搜索：帧与文本嵌入同一空间按距离检索
- 设备端语音转写生成带样式的字幕片段，支持整批撤销
- 文本生成图像/视频素材，并支持按剪辑区间生成配乐

## 适用场景

- 在 macOS 上做多轨视频剪辑并导出 Final Cut Pro XML
- 用自然语言让 agent 完成找镜头、加字幕、配乐的粗剪
- 不联网依赖云端编辑，在本地完成视觉搜索与字幕转写
- 从文本生成素材并直接纳入时间线剪辑

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Cutroom is a native macOS video editor with an AI agent inside. Cut on a real multi-track
> L33: The AI features are powered by a Convex backend (auth, credits, generation, agent).

## 星数曲线

```mermaid
xychart-beta
    title "kuluruvineeth/cutroom 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b2359942c5f5` · [字段定义](../../DATASET.md)*
