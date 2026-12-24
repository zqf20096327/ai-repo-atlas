# AzamatSafarov/hermes-notebooklm-bridge

⭐ 11 · Python · MIT · 推送 2026-05-25 · [GitHub](https://github.com/AzamatSafarov/hermes-notebooklm-bridge) · 个人维护

**将 NotebookLM 研究产物自动接入发布流程的流水线工具**

通过一条命令驱动 NotebookLM：创建笔记本、添加来源，生成音频播客、信息图、思维导图与幻灯片，下载并按平台压缩（Telegram 48kbps 单声道音频、Bluesky 800px 图片），输出到 assets/{slug}/ 目录。认证依赖用户从 Chrome 导出 cookie，之后以 Playwright 无头运行。可作为 Hermes Agent 的技能被调用，由 Agent 接收产物路径并撰写平台草稿。依赖 notebooklm-py、ffmpeg、requests、playwright，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令生成并整理音频/信息图/幻灯片等 NotebookLM 产物
- 按平台自动压缩：Telegram 音频 ~8MB、Bluesky 图片 <2MB
- Chrome cookie 导出认证后无头运行，不绕过 Google 验证
- 可作为 Hermes Agent 技能被自然语言触发

## 适用场景

- 为文章批量生成播客、封面图与幻灯片并直接发布
- 将 NotebookLM 产物自动压缩适配 Telegram/Bluesky 等平台
- 在 Hermes Agent 中用一句话触发文章资料生成与发布流程

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Bridge NotebookLM research artifacts into your publishing pipeline via Hermes Agent.
> L90: This repo is designed to be called from Hermes Agent as a skill. Typical trigger:
> L109: |`ffmpeg`|Audio compression (Telegram) and image resize (Bluesky)|

## 星数曲线

```mermaid
xychart-beta
    title "AzamatSafarov/hermes-notebooklm-bridge 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-24"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-18 11 → 2026-12-24 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2200c8aa7a9f` · [字段定义](../../DATASET.md)*
