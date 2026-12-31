# ChrisChen667788/wind-comic

⭐ 787 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ChrisChen667788/wind-comic) · [官网](https://github.com/ChrisChen667788/wind-comic/blob/main/docs/creator-guide.md) · 个人维护 · 中文 README

**自托管 AI 短剧/漫剧工作台：3D 排演、生成分镜成片**

面向短剧与动态漫画创作者的自托管工作台：将剧本对白拆成分镜清单，在 3D 舞台与导演视角排演机位（焦距、构图、演员站位），再接入外部视频/语音 API 生成片段，重拍单镜并导出带 CJK 硬字幕的成片。本地试用无需 API key（MOCK_ENGINES 占位渲染），正式生成按 provider 计费，内置月预算控制。Docker Compose 部署，支持 NAS 自托管与 Yjs 多人时间线协作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 剧本→分镜拆分，3D 舞台预排机位后再付费生成
- 逐镜角色/服装一致性检查，单镜重拍不破坏其余镜头
- libass 硬字幕烧录与逐镜 TTS + 口型同步
- Yjs CRDT 多人时间线与批量剧集渲染、失败恢复

## 适用场景

- 把对白剧本拆成分镜并在 3D 里预演走位再生成
- 在 NAS/家庭服务器上自托管短剧制作工作流
- 管理跨镜头角色与服装一致性并重拍单镜
- 导出带中文字幕的竖屏短剧成片

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5:  A self-hosted AI film studio for directors who want to change one shot and keep the rest.
> L6:  Turn dialogue into a shot list, rehearse in 3D and cut a subtitled film. Bring your own models.
> L85: > The trial uses `MOCK_ENGINES=1` with placeholder images, solid-color clips and tones. To make a film with live mo

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/wind-comic 星数(近 21 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 730 --> 851
    line [740, 756, 762, 776, 790, 797, 811, 832, 835, 839, 840, 841, 794, 796, 777, 778, 779, 781, 785, 788, 787]
```

2026-12-02 740 → 2026-12-31 787（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `99113e9948cd` · [字段定义](../../DATASET.md)*
