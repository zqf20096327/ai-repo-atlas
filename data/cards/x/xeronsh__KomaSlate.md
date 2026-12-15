# xeronsh/KomaSlate

⭐ 414 · TypeScript · 推送 2026-12-13 · [GitHub](https://github.com/xeronsh/KomaSlate) · [官网](https://xeronsh.github.io/KomaSlate/) · 个人维护 · 中文 README

**面向创作者的本地优先 AI 分镜与短片制作工作室**

基于 DeepSeek Harness（DSH）插件形态的本地短片制作工作台：将剧本拆解、角色锚定、分镜首帧、24fps 视频生成、单镜精修收敛在单宿主进程内，以 SQLite WAL 存储版本快照，支持锁定已满意镜头、A/B 候选对比与回退。通过进程内 MCP 暴露 12 个工具（5 只读诊断 + 7 需人工审批的写操作），内置 FFmpeg 转场/调色/响度均衡与 9:16 重构，可导出 MP4 母版、剪映专业版草稿或 FCPXML v1.9 工程包。四项生成能力默认 dryRun 模拟模式，无 API Key 即可跑通流程；运行需 Node.js 22+、pnpm、DSH 0.3.0-alpha.1 与 ffmpeg/ffprobe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 锁镜保护、按 jobId 落盘的版本快照与 A/B 候选对比
- 12 个进程内 MCP 工具，写操作需人工审批卡片批准
- FFmpeg 母版精修（变速/调色/转场/-16 LUFS/9:16）
- 剪映专业版草稿与 FCPXML v1.9 双非编工程包导出

## 适用场景

- 本地制作 AI 分镜短片并保留可回退的多版本镜头
- 把成片导入剪映、Final Cut Pro 等非编软件继续精修
- 无 API Key 情况下以 dryRun 模拟体验完整工作流

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L54: **KomaSlate**（取自日语分镜格 *Koma* 与影视场记板 *Slate*）是面向创作者与独立开发者的**本地优先、非破坏性开源 AI 短片制作工作室**
> L63: - **🤖 12 工具进程内 MCP + 3 套捆绑 Skill 与人工审批边界**：`dsh/index.js` 自动加载 `komaslate`、`komaslate-pacing` 与 `komaslate-post` 工作
> L118: - **零成本本地体验**：四项能力默认开启各自独立的 `dryRun` 模拟模式（无需 API Key 即可跑通剧本规划、本地模拟生成、24fps 审片、PostFX 精修、9:16 合成与剪映/FCPXML 导出）

## 星数曲线

```mermaid
xychart-beta
    title "xeronsh/KomaSlate 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-15"]
    y-axis "stars" 412 --> 415
    line [413, 414, 414]
```

2026-11-08 413 → 2026-12-15 414（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `572c586404bc` · [字段定义](../../DATASET.md)*
