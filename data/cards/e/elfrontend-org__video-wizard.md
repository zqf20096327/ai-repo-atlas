# elfrontend-org/video-wizard

⭐ 18 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/elfrontend-org/video-wizard) · 组织维护

**自托管短视频 AI 工具：找爆款片段、生成字幕并渲染竖屏视频**

面向自托管部署的短视频制作工具集：从源素材测量区间生成可编辑的 Shorts 项目，提供字幕生成（上传/粘贴 YouTube 链接→Whisper 转录→9 种字幕模板→Remotion 渲染）与完整流水线（转录→GPT-4o 给 30-90 秒片段打分→渲染胜出片段）。基于 Next.js 16 + FastAPI + PostgreSQL 17，长任务走 Postgres 任务队列（无 Redis），支持 Better Auth 账户体系、品牌套件覆盖与逐用户任务历史。提供 Docker Compose 部署；本地 Whisper 与手动剪辑无需 provider key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完整流水线：Whisper 转录 → GPT-4o 对 30-90s 片段打分 → Remotion 渲染
- 9 种字幕模板与多输出格式（9:16/1:1/4:5/16:9），品牌套件统一覆盖 logo/颜色/字体
- Postgres 任务队列（SKIP LOCKED + 指数退避重试），/jobs 页实时显示进度
- 支持 Docker Compose 部署，本地 Whisper 与手动剪辑无需 provider key

## 适用场景

- 把长视频切片为 TikTok/Reels/Shorts 竖屏短视频
- 为视频批量生成可编辑的多模板字幕
- 在本地私有环境自托管整套视频处理流水线

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L24: |**Subtitle Generator**|`/subtitle-generator`|Upload or paste YouTube → transcribe (Whisper) → edit subtitles → pic
> L25: |**Video Wizard**|`/video-wizard`|Full pipeline: transcribe → GPT-4o scores 30-90s viral clips → render the winners

## 星数曲线

```mermaid
xychart-beta
    title "elfrontend-org/video-wizard 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-02 18 → 2026-12-04 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `d0d392e2d18d` · [字段定义](../../DATASET.md)*
