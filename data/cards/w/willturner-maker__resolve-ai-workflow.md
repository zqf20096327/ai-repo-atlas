# willturner-maker/resolve-ai-workflow

⭐ 48 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**给剪辑师在 Mac 上用本地 LLM 驱动 DaVinci Resolve 的脚本化工作台**

以脚本形式交付的一套后期制作工作台安装与启动方案：在单台 Apple Silicon Mac 上运行本地 LLM 引擎（Splash），通过 OpenCode agent 经三个 MCP 服务器操作 DaVinci Resolve Studio，另有 headless Blender 标题管线、whisper.cpp 本地转录、可选视觉信号模块与 :8280 实时观测面板。数据不出机器（除可选 Brave Search 检索），编辑路径无需 API key。依赖 Resolve Studio 的外部脚本权限，并提供 dry-run/confirm-token 等护栏机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- install.sh/start.sh 一键装启：本地 LLM 引擎 + OpenCode agent + 三个 Resolve MCP 服务器
- 74 个 MCP 工具覆盖媒体池、时间线、调色、渲染队列与 ffprobe 回读校验
- headless Blender 管线生成透明 EXR 标题并导入 Resolve
- 本地转录（whisper.cpp）与可选人脸检测/关键点模块（YuNet+SFace/MediaPipe）

## 适用场景

- 在一台 Mac 上搭建全本地、无云依赖的 AI 辅助剪辑工作流
- 让 agent 读取时间线、规划并执行剪辑、标记、Fusion 与渲染
- 用本地模型给时间线生成字幕与转写文本
- 需要 dashboard 观测本地引擎 KV 缓存与解码性能

## 场景标签

`工作流自动化` `语音识别` `人脸识别` · 领域:效率与自动化

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L12: fully local LLM**, operating **DaVinci Resolve Studio** through three MCP
> L13: servers, with **Blender rendered headless** for titles and generated content,

## 星数曲线

```mermaid
xychart-beta
    title "willturner-maker/resolve-ai-workflow 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 37 --> 49
    line [38, 40, 45, 46, 47, 48, 48]
```

2026-12-10 38 → 2026-12-27 48（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `dba941ccd34c` · [字段定义](../../DATASET.md)*
