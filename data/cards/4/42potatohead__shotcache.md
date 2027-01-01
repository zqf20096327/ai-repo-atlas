# 42potatohead/shotcache

⭐ 3 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/42potatohead/shotcache) · [官网](https://pypi.org/project/shotcache/) · 个人维护

**创意媒体与 AI 流水线的本地增量构建缓存工具**

面向创意媒体与 AI 生成流水线的本地构建工具：用户声明产物及其依赖关系（JSON manifest），ShotCache 校验并复用已验证输出，仅重建变更部分，支持 plan/run/report/export 等命令。与 ComfyUI、Blender、Piper 语音及 Gemini/ElevenLabs 付费语音 API 可选集成，远程调用需显式 opt-in 且不自动重试。核心无第三方 Python 依赖，需 Python 3.11+ 与 FFmpeg/ffprobe，导出依赖支持硬链接的文件系统。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 manifest 的增量构建：冷/热/编辑三种构建演示缓存命中统计
- 可选本地 ComfyUI 适配器，提交可信工作流并支持 pending 任务显式恢复
- 内置 ffmpeg.still/ffmpeg.normalize/拼接动作，拼接前用 ffprobe 预检元数据
- quarantine 清理与 retention-plan 等咨询性缓存维护命令，不自动删除

## 适用场景

- ComfyUI 工作流换提示词/种子批量出图时只重跑变更镜头
- Blender 打包场景渲染独立帧并缓存复用
- 本地 Piper 配音或自备 Gemini/ElevenLabs key 生成旁白并合成视频
- 修改单个镜头后仅重建该镜头与成片

## 场景标签

`工作流自动化` `图像生成` `语音合成` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L7: ShotCache is a local-first build tool for creative media and AI
> L22: - Reuse an existing ComfyUI API export with different prompts and seeds per shot.
> L24: - Generate and cache local Piper voiceovers or use your own Gemini/ElevenLabs

## 星数曲线

```mermaid
xychart-beta
    title "42potatohead/shotcache 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2aad32eae579` · [字段定义](../../DATASET.md)*
