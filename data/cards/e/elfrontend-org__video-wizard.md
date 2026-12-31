# elfrontend-org/video-wizard

⭐ 19 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/elfrontend-org/video-wizard) · 组织维护

**自托管短视频 AI 工具集：选片、字幕、竖版渲染**

自托管的短视频制作工作台：从源片与脚本生成版本化项目。Shorts 页按测量范围切分片段，Designer 编辑图层与字幕并保存修订；Subtitle Generator 上传视频或粘贴 YouTube 链接后经 Whisper 转写、9 套模板编辑、Remotion 渲染；Video Wizard 管线用 GPT-4o 对 30–90 秒片段打分选出爆款候选。架构为 Next.js 16 + FastAPI + PostgreSQL 17，任务经 Postgres 队列原子认领并带指数退避重试；支持 Codex/Claude Code 的技能与 MCP 接入。本地 Whisper 与手动剪辑无需 provider key。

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

- GPT-4o 对 30–90 秒片段打分选爆款，全管线转写→评分→渲染
- Whisper 转写 + 9 套字幕模板 + Remotion 渲染（含 hormozi/mrbeast 风格）
- Postgres 任务队列：SELECT FOR UPDATE SKIP LOCKED 原子认领、指数退避重试
- 为 Codex 与 Claude Code 提供 Studio/CLI/MCP 三类共享技能

## 适用场景

- 把长视频自动切成竖版短视频并加字幕
- 为 TikTok/Reels/Shorts 批量产出 9:16 内容
- 自托管管理字幕生成、渲染与分析任务的完整工作流
- 在 Codex/Claude Code 对话中操作剪辑项目

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L49: |**Video Wizard**|`/video-wizard`|Full pipeline: transcribe → GPT-4o scores 30-90s viral clips → render the winners
> L127: - **Backend:** Python 3.11 + FastAPI, OpenAI Whisper, MediaPipe,

## 星数曲线

```mermaid
xychart-beta
    title "elfrontend-org/video-wizard 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-27", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-02 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `a18b019858f7` · [字段定义](../../DATASET.md)*
