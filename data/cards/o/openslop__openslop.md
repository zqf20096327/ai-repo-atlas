# openslop/openslop

⭐ 54 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/openslop/openslop) · [官网](https://openslop.ai) · 组织维护

**开源 AI 制作工作室：对话式生成影片/有声书/动画成片**

浏览器端运行的 AI 内容生产工作流工具，将文本脚本、图像、视频、语音、音乐生成串联到画布式分镜中，按卡片依赖顺序批量生成，支持逐词字幕、四轨时间线与最高 4K 的 MP4 导出（Remotion Lambda 渲染）。提供在线版（邀请制）与本地模式（npm 运行，项目留在本机）。用户自带各家 AI 账号密钥，密钥存于 Supabase Vault。也可通过 MCP 接入外部 agent 驱动创作。当前为 private beta。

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

- 分镜卡片模型：speech/image/video/sound/music 各自可选模型，编辑 prompt 后标记 Stale 及原因
- 自带密钥（BYOK）：Anthropic/OpenAI/fal.ai/Runware/Cartesia/ElevenLabs，密钥存 Supabase Vault
- 导出最高 4K MP4，Remotion Lambda 并行渲染；240+ Google Fonts 字幕预设
- 支持通过 MCP 接入外部 agent（Claude Code、Cursor 等 20+）驱动制作

## 适用场景

- 用一句话描述生成短片、动画或剧情视频并导出成片
- 制作有声书或配乐/配音的视频内容
- 在本地电脑上用自己的 API key 离线管理项目与生成

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L31: OpenSlop wires all your favorite AI tools into one workflow so you can make good-looking video in minutes, no more 
> L88: Hosted models come with your account. Paste a key for Anthropic, OpenAI, fal.ai, Runware, Cartesia, or ElevenLabs a
> L166: Images from Runware, video from Runware and fal.ai, voices from Cartesia, music and sound effects from ElevenLabs,

## 星数曲线

```mermaid
xychart-beta
    title "openslop/openslop 星数(近 12 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 38 --> 55
    line [39, 40, 41, 42, 43, 46, 47, 48, 49, 52, 54, 54]
```

2026-11-26 39 → 2026-12-25 54（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `94adc7bdb5c6` · [字段定义](../../DATASET.md)*
