# kajisho5/video-production-agent

⭐ 11 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kajisho5/video-production-agent) · 个人维护

**AI 视频制作编排器：计划、审核并经 ffmpeg-skill 渲染视频**

将 kajisho5/ffmpeg-skill 作为媒体处理引擎，本仓库承担编排（Production Brain）：从 brief 提取需求 → 探测/静音/响度分析 → 推理决策 → 生成计划 → 校验 → 执行剪辑/响度/导出 → QA → 报告与溯源。AI（Anthropic Claude）仅基于测量结果与依頼文给出制作推荐，无引用的推荐被丢弃，执行与否由 policy 与验证决定；未配置 AI provider 时以完全确定性的管道运行。通过 MCP server 暴露 12 个 tool，带四级权限类与两阶段确认机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 AI 配置时可完全确定性运行，AI 推荐须附引用否则丢弃
- MCP server 提供 12 个 tool，权限分 read/write/destructive/publish 四类
- destructive/publish 操作需一次性 confirm_token 两阶段确认
- 支持转录、人脸打码（YuNet）、幻灯片检测、无素材文字 PV 等多条制作路径

## 适用场景

- 把口播视频按 YouTube 竖屏规格自动剪辑并配字幕
- 录音素材的卡片/录制文件夹归档与校验和盘点
- 录制视频中的幻灯片切换段测量与人脸模糊处理

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L7: AI Video Production Orchestrator. `kajisho5/ffmpeg-skill` を **Media Processing Engine (Hands)** として使い、本リポジトリは **Prod
> L23: AI（Claude）: `pip install -e '.[ai]'` の上で `VIDEO_AGENT_AI_PROVIDER=anthropic`（資格情報は `ANTHROPIC_API_KEY` か `ant auth 

## 星数曲线

```mermaid
xychart-beta
    title "kajisho5/video-production-agent 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-27", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-21 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `3c0cc80a79c7` · [字段定义](../../DATASET.md)*
