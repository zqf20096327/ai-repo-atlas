# openslop/openslop

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/openslop/openslop) · [官网](https://openslop.ai) · 组织维护

**对话式 AI 视频/有声书制作工作室：一站式生成成片**

开源 AI 制作工作室，通过聊天界面串联图像、视频、语音、音乐模型，产出视频、剧集、有声书等成片。核心机制为分镜卡片画布（台词/图像/视频/声音/音乐五类卡片）、逐卡片选模型、依赖图驱动的批量生成与 Stale 标记、四轨时间线播放器，导出经 Remotion Lambda 渲染最高 4K MP4。用户自带各家 API key（存于 Supabase Vault），未配置的 provider 回退到 mock。在线版需邀请，本地模式可在 macOS/Windows/Linux 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 分镜卡片画布：每卡片独立选模型、拖拽重排、插入五类元素
- Generate all 按依赖图排队生成，改提示词后卡片标记 Stale 及原因
- 自带密钥接入 Runware/ElevenLabs/Cartesia/Anthropic，未配置则回退 mock
- 导出 4K MP4，经 Remotion Lambda 分块并行渲染

## 适用场景

- 用一句话描述生成带配音、音乐、字幕的短视频
- 制作有声书或故事类视频并保持角色与画风一致
- 本地模式用自己的 API key 离线管理项目数据

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L30: OpenSlop wires all your favorite AI tools into one workflow so you can make good-looking video in minutes, no more 
> L110: ## Supported providers
> L63: Every scene is a stack of cards: speech, image, video, sound, music. Edit any prompt, pick a model per card, drag t

## 星数曲线

```mermaid
xychart-beta
    title "openslop/openslop 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 42, 43, 43]
```

2026-11-26 39 → 2026-12-06 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8d3235f85bc1` · [字段定义](../../DATASET.md)*
