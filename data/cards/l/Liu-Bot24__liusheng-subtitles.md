# Liu-Bot24/liusheng-subtitles

⭐ 65 · JavaScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/Liu-Bot24/liusheng-subtitles) · [官网](https://blog.liu-qi.cn/tools) · 个人维护 · 中文 README

**给无字幕/外语流媒体视频生成并翻译字幕的 Chrome 扩展**

流声字幕是一款 Chrome 扩展，在浏览器侧边栏自动发现网页视频来源并处理音频，调用用户配置的 ASR 服务生成原文字幕，再通过 LLM 翻译接口产出译文字幕，支持原文/译文/双语三种显示并叠加到播放器。可编辑译文、校正时间轴、删除错误字幕段，支持导入 SRT/VTT/ASS/JSON 并导出 SRT，字幕缓存保存在本机。长任务迁移到持久化 offscreen 执行链路，后台重启后可恢复。API 密钥与音频只发往用户自行配置的服务。可从 Chrome Web Store 安装或以开发者模式加载源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动发现网页视频来源，支持本地视频文件，生成原文/译文/双语字幕
- 识别支持 OpenAI Whisper、Groq Whisper、xAI Grok、Fun-ASR 和自定义接口
- 翻译支持 OpenAI-compatible、Anthropic-compatible 等 LLM 接口
- 字幕编辑、时间轴校正、SRT/VTT/ASS/JSON 导入与 SRT 导出

## 适用场景

- 给没有字幕的课程或直播回放生成字幕
- 把外语视频内容翻译成所选语言并双语显示
- 导出并手动编辑 SRT 字幕文件

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9: 流声字幕是一款 Chrome 扩展，用来给网页视频生成字幕并翻译。适合没有字幕、字幕缺失，或需要把外语内容翻译成所选目标语言的流媒体影视、动漫、课程、访谈和直播回放。
> L34: - 支持 OpenAI Whisper、Groq Whisper、xAI Grok、Fun-ASR 和自定义识别接口。
> L35: - 支持 OpenAI-compatible、Anthropic-compatible 等 LLM 翻译接口。

## 星数曲线

```mermaid
xychart-beta
    title "Liu-Bot24/liusheng-subtitles 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-25", "2026-11-30", "2026-12-01"]
    y-axis "stars" 59 --> 66
    line [60, 61, 60, 63, 64, 65, 65]
```

2026-10-29 60 → 2026-12-01 65（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `aa36884feace` · [字段定义](../../DATASET.md)*
