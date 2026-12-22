# openslop/openslop

⭐ 49 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/openslop/openslop) · [官网](https://openslop.ai) · 组织维护

**开源 AI 视频制作工作室：聊天式生成影片、有声书与音乐视频**

将多个 AI 服务接入统一工作流的浏览器端制作工具：输入一句话或粘贴脚本，由左侧 copilot 读取脚本、撰写场景，并以分镜卡片（语音、图像、视频、声音、音乐）组织内容，按依赖顺序生成，编辑后标记 Stale 提示重新生成。提供播放器与四轨时间线、字幕、角色一致性、模板、版本历史，导出最高 4K MP4（Remotion Lambda 渲染）。用户自带各服务商 API key（存于 Supabase Vault）；在线版为邀请制 private beta，本地模式可在 macOS/Windows/Linux 自行运行。技术栈为 Next.js 16 + React 19 + Supabase。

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

- 分镜卡片式画布：每场景含语音/图像/视频/声音/音乐五类卡片，可按卡选模型
- Generate all 按依赖图排队生成，改动后卡片标记 Stale 及原因
- 自带 key 接入 Anthropic/OpenAI/fal.ai/Runware/Cartesia/ElevenLabs，密钥存 Supabase Vault
- 支持通过 MCP 接入外部 agent 制作视频

## 适用场景

- 聊天式一句话生成短片、有声书或纪录片初稿
- 本地模式用自有 API key 在自己电脑上制作视频
- 维持角色与画风一致性的系列内容创作

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L4:  The open-source AI production studio. Chat your way to finished films, shows, audiobooks, music videos, documentari
> L31: OpenSlop wires all your favorite AI tools into one workflow so you can make good-looking video in minutes, no more 
> L56: The copilot lives in the left panel. It reads the script, outlines the story, writes the scenes, and fits each vide

## 星数曲线

```mermaid
xychart-beta
    title "openslop/openslop 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-22"]
    y-axis "stars" 38 --> 50
    line [39, 40, 41, 42, 43, 46, 47, 48, 49]
```

2026-11-26 39 → 2026-12-22 49（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f0dd4d531f17` · [字段定义](../../DATASET.md)*
