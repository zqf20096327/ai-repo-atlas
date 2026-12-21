# xeronsh/KomaSlate

⭐ 416 · TypeScript · 推送 2026-12-15 · [GitHub](https://github.com/xeronsh/KomaSlate) · [官网](https://xeronsh.github.io/KomaSlate/) · 个人维护 · 中文 README

**本地优先的 AI 分镜与短片制作工作室，直出剪映/FCPXML 工程**

面向创作者与独立开发者的开源 AI 短片制作工作台：将剧本拆解、角色锚点、分镜首帧、24fps 视频生成、单镜精修与多版本快照收敛在 DeepSeek Harness（DSH）单宿主加本地 SQLite WAL 中，支持锁镜保护、A/B 候选对比与一键回退；后期提供纯 FFmpeg 转场调色、9:16 竖屏重构，可导出 MP4 母版、剪映专业版草稿或 FCPXML v1.9 工程包。所有修改类操作经 MCP 工具写入待审批卡片，由创作者批准后执行。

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

- 锁镜保护、A/B 候选对比与非破坏性版本回退
- 12 个进程内 MCP 工具（5 只读 + 7 待审批写）与 3 套捆绑 Skill
- FFmpeg 后期精修：变速、调色、转场、响度均衡、9:16 重构
- 剪映专业版草稿与 FCPXML v1.9 双非编工程包导出

## 适用场景

- 用 AI 生成短剧/漫剧分镜并逐镜精修
- 导出剪映或 Final Cut Pro 工程继续人工剪辑
- 无 API Key 时用 dryRun 模式本地体验完整流程

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L54: **KomaSlate**（取自日语分镜格 *Koma* 与影视场记板 *Slate*）是面向创作者与独立开发者的**本地优先、非破坏性开源 AI 短片制作工作室**
> L56: 不同于消耗黑盒积分、改一处重跑全片的闭源云端工具，KomaSlate 将剧本拆解、角色锚点、分镜首帧、24fps 视频、单镜精修与多版本快照完全收敛在 **DeepSeek Harness (`DSH`) 单宿主 + 本地 SQL

## 星数曲线

```mermaid
xychart-beta
    title "xeronsh/KomaSlate 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 412 --> 417
    line [413, 414, 415, 416, 416]
```

2026-11-08 413 → 2026-12-21 416（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `487111e84143` · [字段定义](../../DATASET.md)*
