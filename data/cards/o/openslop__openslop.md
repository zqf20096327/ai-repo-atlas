# openslop/openslop

⭐ 43 · TypeScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/openslop/openslop) · [官网](https://openslop.ai) · 组织维护

**开源 AI 影音制作工作室：对话式生成影片/有声书/MV**

将多个 AI 服务接入同一工作流的网页端内容生产工具：输入一句话或已有剧本，由左侧 copilot 读取并生成大纲、剧本与分场，每个场景以语音、图像、视频、音效、音乐卡片组织，可逐卡选择模型并按依赖顺序批量生成，带四轨时间线播放器、逐词字幕、Remotion 云端/本地渲染导出最高 4K MP4。提供在线托管版（邀请制）与本地模式（npm 运行于本机），模型接入采用自带账号密钥方式，密钥存于 Supabase Vault。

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

- 场景卡片化分镜：语音/图像/视频/音效/音乐逐卡选模型，拖拽排序
- Generate all 按依赖图排队生成，改动提示词后标记 Stale 及原因
- 自带密钥接入 Anthropic、OpenAI、fal.ai、Runware、Cartesia、ElevenLabs，密钥存 Supabase Vault
- 支持通过 MCP 连接外部 agent 操作；Remotion Lambda 并行渲染导出最高 4K

## 适用场景

- 用一句话或现成剧本生成短片、有声书、音乐视频
- 在分镜画布上逐卡调整模型与提示词后一键批量生成
- 本地模式在自己电脑上运行，项目与视频保存在本机

## 场景标签

`图像生成` `视频生成` `语音合成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L4:  The open-source AI production studio. Chat your way to finished films, shows, audiobooks, music videos, documentari
> L87: Hosted models come with your account. Paste a key for Anthropic, OpenAI, fal.ai, Runware, Cartesia, or ElevenLabs a
> L95: Run OpenSlop on your own Mac, Windows or Linux computer. Your projects and videos stay with you.

## 星数曲线

```mermaid
xychart-beta
    title "openslop/openslop 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 42, 43, 43]
```

2026-11-26 39 → 2026-12-09 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `684373b610fd` · [字段定义](../../DATASET.md)*
