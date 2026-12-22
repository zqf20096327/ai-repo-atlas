# iahojenews/newsreel

⭐ 3 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/iahojenews/newsreel) · [官网](https://iahojenews.github.io/newsreel/) · 组织维护

**本地运行的 AI 视频生成桌面应用：从选题到发布全自动流水线**

免费、本地优先的桌面应用（macOS/Windows），将频道构想转化为成品视频、Shorts 与播客：带来源核验的资料检索、脚本撰写、克隆声音旁白、动画场景渲染，并经 YouTube、TikTok、Instagram 等平台官方 API 发布。写作环节可用本地模型（Ollama/llama.cpp/LM Studio）、Claude 或混合；内置 `newsreel local-first-check` 审计配置中仍依赖付费许可的部分。发布前需用户审批，部分平台尚在应用审核中。开发者场景提供源码安装、demo 与 Docker 路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音克隆与 TTS 本地运行（VoxCPM2），Whisper 逐词校验，支持 6 种语言及互配配音
- 写作模型可选本地 LLM、Claude 或混合，并按硬件推荐模型
- 9 平台官方 API 一键 Connect 发布，令牌留存本地
- 内建实验、A/B 缩略图测试与 Thompson Sampling bandit 学习机制

## 适用场景

- 在自己电脑上无人值守运营每日新闻或长视频频道
- 用克隆声音批量制作 Shorts、Reels 与 TikTok 竖版视频
- 同一脚本同步产出播客与订阅文章
- 完全不依赖付费云服务跑通视频生产流水线

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L11: **Newsreel is a free, local-first desktop app that turns a channel idea into finished videos, Shorts and podcasts: 
> L30: |Writing|a local model (Ollama, llama.cpp, LM Studio), Claude, or a hybrid of both — your choice, measured on a gol

## 星数曲线

```mermaid
xychart-beta
    title "iahojenews/newsreel 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `47cb4d3a371d` · [字段定义](../../DATASET.md)*
