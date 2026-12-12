# osbytes/reelsaw

⭐ 34 · TypeScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/osbytes/reelsaw) · [官网](https://reelsaw.com/) · 组织维护

**自托管 AI 视频剪辑器：长视频自动生成竖屏短片**

自托管的长视频转短视频工具：粘贴 YouTube 链接或上传视频后，系统转录内容，由 LLM 挑选可剪辑片段，渲染 9:16（或 4:5、1:1、16:9）竖屏短片，带逐字高亮字幕与 hook 覆盖层。核心机制包括五队列流水线（ingest→transcribe→refine→pick→render，worker 中断后从检查点恢复）、基于强制对齐的填充词切除、YuNet 人脸检测与 LR-ASD 说话人识别驱动的自动重新构图。同一代码另有托管服务按源视频分钟计费。支持按范围剪辑、MCP server 接口与 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商模型配置：语言/转录/字幕对齐模型均为 provider:model 字符串，可全本地无 API key 运行
- YuNet + LR-ASD 驱动的 face/split/stack/fit 自动重构图与说话人跟随裁切
- 五队列流水线，worker 中断后从检查点恢复渲染
- 强制对齐定位并逐缝校验的填充词跳剪与卡拉OK逐字字幕

## 适用场景

- 把播客或访谈长视频批量切成竖屏短片发布
- 本地无 API key 环境下用 Ollama/vLLM 完整跑通剪辑流程
- 只对长视频的指定时间段生成剪辑以节省转写分钟数
- 通过编辑器手动调整构图分段、字幕位置与冷开场

## 场景标签

`语音识别` `人脸识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L11: Self-hosted, AI-powered long-form → short-form video clipper. Paste a YouTube link or upload a video; Reelsaw trans
> L35: - **Any AI vendor** – language model, transcription model and caption-alignment model are each a `provider:model` s

## 星数曲线

```mermaid
xychart-beta
    title "osbytes/reelsaw 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-12"]
    y-axis "stars" 8 --> 36
    line [10, 11, 12, 15, 20, 21, 23, 26, 28, 30, 32, 33, 34, 34]
```

2026-11-13 10 → 2026-12-12 34（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e85ef1363cc5` · [字段定义](../../DATASET.md)*
