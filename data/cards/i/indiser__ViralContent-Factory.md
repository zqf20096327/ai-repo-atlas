# indiser/ViralContent-Factory

⭐ 25 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/indiser/ViralContent-Factory) · [官网](https://indiser.github.io/ViralContent-Factory/) · 个人维护

**把 Reddit 故事自动转成 TikTok/Shorts 短视频的流水线**

三阶段自动化内容生成流水线：Phase 1 经 Arctic Shift 公共归档 API 抓取 30+ 个 subreddit 的故事帖，经 LLM 做语言过滤、爆点标题生成、SEO 标签与俚语规范化；Phase 2 用 Edge-TTS 合成按性别匹配的旁白并导出词级时间戳；Phase 3 用 MoviePy 合成 9:16 竖版视频，配游戏录屏背景与逐词同步字幕。LLM 路由在 Groq、Cerebras、Gemini、HuggingFace、OpenRouter 间按任务分流并自动故障切换，需至少一个 API key。视频仅生成到本地文件夹，上传需人工或另行脚本处理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 多服务商路由：按任务分流快/强模型，检测 429/400 后自动切换
- Edge-TTS 神经语音合成与词级时间戳字幕同步
- Arctic Shift 公共归档 API 抓帖，无需 Reddit 登录或 cookie
- JSON 持久化去重数据库与按平台的上传状态标记

## 适用场景

- 定时批量把 Reddit 故事渲染成短视频并收到邮件提醒
- 为短视频账号批量准备带字幕的竖版口播视频
- 多 LLM 账号配额下自动切换保证流水线不中断

## 场景标签

`语音合成` `视频生成` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L25: **ViralContent Factory** is an end-to-end automated content generation system that transforms Reddit stories into p
> L79: - **Multi-Provider Architecture**: Supports 5 AI providers with automatic failover
> L120: |**AI/LLM**|Multi-Provider Router|Groq, Cerebras, Gemini, HuggingFace, OpenRouter|

## 星数曲线

```mermaid
xychart-beta
    title "indiser/ViralContent-Factory 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-04", "2026-12-20", "2026-12-21"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a3e0f9b53369` · [字段定义](../../DATASET.md)*
