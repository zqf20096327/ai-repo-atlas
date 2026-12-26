# openslop/openslop

⭐ 54 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/openslop/openslop) · [官网](https://openslop.ai) · 组织维护 · 中文 README

**给创作者的 AI 影音制作工作室：对话式生成视频/有声书/配乐**

基于 Next.js/Supabase/Remotion 的开源 AI 内容生产工具：用户输入一行描述或既有剧本，内置 copilot 读取剧本、拆分场景并写入画布；每个场景由语音、图像、视频、声音、音乐卡片组成，可逐卡选择模型、一键按依赖顺序生成，编辑后标记 Stale；提供五轨时间线播放器、逐词字幕、角色一致性、版本历史，最终经 Remotion Lambda 并行渲染导出最高 4K 的 MP4。在线版邀请制，本地模式可在自有电脑运行，密钥存于 Supabase Vault。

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

- 场景卡片式分镜：语音/图像/视频/声音/音乐五类元素，逐卡选模型
- Generate all 按依赖图排队生成，改动提示词后标记 Stale 及原因
- 自带密钥（Anthropic/OpenAI/fal.ai/Runware/Cartesia/ElevenLabs），存于 Supabase Vault
- Remotion 渲染导出 MP4 最高 4K，五轨时间线与逐词字幕

## 适用场景

- 用一行描述或既有剧本生成短片、动画、纪录片
- 制作带一致角色与配音的有声书或音频剧
- 为音乐视频或故事片生成分镜并逐卡调整提示词

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L4:  The open-source AI production studio. Chat your way to finished films, shows, audiobooks, music videos, documentari
> L88: Hosted models come with your account. Paste a key for Anthropic, OpenAI, fal.ai, Runware, Cartesia, or ElevenLabs a
> L131: |Video|Remotion 4 (composition, rendering, player)|

## 星数曲线

```mermaid
xychart-beta
    title "openslop/openslop 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 38 --> 55
    line [39, 40, 41, 42, 43, 46, 47, 48, 49, 52, 54, 54]
```

2026-11-27 39 → 2026-12-26 54（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `90f76b88add8` · [字段定义](../../DATASET.md)*
