# PalmerFly/youtube-channel-automation

⭐ 3 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/PalmerFly/youtube-channel-automation) · [官网](https://palmerfly.github.io/youtube-channel-automation/) · 个人维护

**自托管 YouTube 频道自动化工具：选题、写稿、制视频、排期上传**

在自己电脑上运行 YouTube 频道自动化流程的命令行工具：从给定主题生成五个选题、按来源逐句写脚本、用本地语音（kokoro-onnx）或可选 HeyGen 数字人渲染视频、生成缩略图与元数据，经用户逐条批准后通过 YouTube 官方 API 私密上传并按空闲时段排期，再按频道中位数数据出报告。为防批量生产内容内置来源核对、重复率超 30% 拒绝、每视频两问等限制。仅实测于 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 选题→脚本→视频→缩略图→上传排期的端到端自动化，每步需用户批准
- 语音、字幕、缩略图、视频渲染均在本机完成，仅文本生成需付费 AI
- 逐字核对来源事实，脚本重复率超 30% 即拒绝
- 仓库兼作 agent skill，可由 Claude Code 等编程代理驱动

## 适用场景

- 自动化运营一个无人出镜的 YouTube 频道
- 为长视频和 Shorts 批量起草脚本并审核后发布
- 用本地 Ollama 模型减少文本生成的付费开销

## 场景标签

`视频生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: YouTube Channel Automation is an open-source tool that runs a YouTube channel from your own computer, from the idea 
> L100: |Provider|`provider`|Key|

## 星数曲线

```mermaid
xychart-beta
    title "PalmerFly/youtube-channel-automation 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `15e6105ed028` · [字段定义](../../DATASET.md)*
