# openslop/openslop

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openslop/openslop) · [官网](https://openslop.ai) · 组织维护 · 中文 README

**开源 AI 影音制作工作室：对话式生成电影、播客与音乐视频**

基于 Next.js + Supabase + Remotion 的浏览器端创作工具：输入一行描述或粘贴剧本，由左侧 copilot 读取并生成脚本、分镜与场景；每个场景由语音、图像、视频、声音、音乐五类卡片组成，可逐卡选择模型，Generate all 按依赖顺序排队生成，修改提示词后卡片标记 Stale。带五轨时间线播放器、240+ 字体字幕、最高 4K MP4 导出（Remotion Lambda 渲染）、版本历史与角色一致性。在线版邀请制，本地模式以 npm run local 在 macOS/Windows/Linux 运行，密钥存于 Supabase Vault。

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

- 剧本 copilot 生成场景并实时落到画布
- 五类元素卡片式分镜，逐卡选模型，依赖感知的批量生成与 Stale 标记
- 五种 provider 密钥自带账户接入（BYOK），密钥存 Supabase Vault
- 五轨时间线播放器与 4K MP4 导出（Remotion Lambda 并行渲染）

## 适用场景

- 从一句话生成带分镜与配音的短视频
- 制作有声书或睡眠故事类内容
- 为已有剧本批量生成画面、配音与字幕并导出成片

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L4:  The open-source AI production studio. Chat your way to finished films, shows, audiobooks, music videos, documentari
> L88: Hosted models come with your account. Paste a key for Anthropic, OpenAI, fal.ai, Runware, Cartesia, or ElevenLabs a
> L166: Images from Runware, video from Runware and fal.ai, voices from Cartesia, music and sound effects from ElevenLabs,

## 星数曲线

```mermaid
xychart-beta
    title "openslop/openslop 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 41 --> 60
    line [42, 43, 46, 47, 48, 49, 52, 54, 55, 58, 59, 59]
```

2026-12-04 42 → 2027-01-02 59（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7f27e19ea4e7` · [字段定义](../../DATASET.md)*
