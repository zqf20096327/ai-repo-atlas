# rekanara/nara-clipper

⭐ 5 · TypeScript · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/rekanara/nara-clipper) · [官网](https://clipper.rekanara.id) · 组织维护

**自托管视频切片引擎：长视频一键生成竖屏字幕短片**

面向短视频剪辑者与剪辑工作室的自托管切片引擎：上传长视频或粘贴 YouTube 链接，一键输出带逐词字幕的竖屏短片（MP4/ZIP），并提供仪表盘跟踪各阶段进度。架构分三部分：Python 3.12 引擎包（分析、recipe、渲染、worker 与 CLI）、Go 后端（Fiber + Postgres）与 pnpm 前端仪表盘；AI 每一步均提供本地路径，支持模型链回退与轮询配置。当前为 v1.0（Phase 1），README 注明存在已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 上传长视频或 YouTube 链接一键生成竖屏短片与逐词字幕
- 每个 AI 步骤均提供本地运行路径，支持自托管
- 多说话人场景可跟随发言人并在对话时上下分屏
- 完整后台：RBAC、2FA、审计日志、worker 队列、AI provider 配置（回退/轮询）

## 适用场景

- 把播客长视频批量切成竖屏短片发布到短视频平台
- 自托管为剪辑团队提供私有化的切片流水线
- 为 YouTube 内容生成逐词字幕的短视频

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: Open source (AGPL-3.0) clip engine for clippers and clipping agencies: upload a long video or paste a YouTube link, 
> L8: engine/          Python 3.12 package `naraclipper`: core (analysis, recipe, render), worker, CLI
> L68: cd engine && uv sync && uv run naraclipper doctor     # needs FFmpeg >= 6

## 星数曲线

```mermaid
xychart-beta
    title "rekanara/nara-clipper 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-18 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `c5c3602b10d9` · [字段定义](../../DATASET.md)*
