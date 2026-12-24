# perso-ai/perso-dubbing-plugin

⭐ 41 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/perso-ai/perso-dubbing-plugin) · [官网](https://perso.ai/dubbing) · 组织维护

**让编码代理调用 API 为视频配音、做字幕与剪辑的插件**

一个面向编码代理（Claude Code、Codex、Cursor 等）的 Agent Skills 插件，通过 Perso Dubbing API 提供视频配音（含声音克隆与唇形同步）、语音分离、语音转 SRT、字幕翻译与样式烧录、竖屏短片切割、AI 高光挑选及文本转语音。字幕翻译/烧录/按时间码剪辑在本地执行且免费，配音等服务器任务按秒或按字符计费，需 Perso 账号登录获取密钥；断点续跑且不重复计费已完成分段。运行仅需 Node.js 18+，本地烧录依赖 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配音支持声音克隆与唇形同步，单次上传输出多语言
- 字幕翻译保留原始时间轴并做超长/过快行 QA 检查
- 本地字幕样式烧录（12 种预设）不上传、无需账号
- 中断任务可从断点恢复，不重复计费已完成部分

## 适用场景

- 把视频课程或内容批量配音成多种语言
- 为无字幕视频生成原语言 SRT 并翻译成目标语言
- 从长视频切出竖屏短片或 AI 挑选高光片段
- 把脚本或文档转成带所选音色的音频文件

## 场景标签

`语音合成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: **Every video, every language. Dub, subtitle, and clip right from your coding agent.**
> L80: One run takes a file, a whole folder, or a YouTube/TikTok URL and dubs it into several languages from a single uplo
> L96: **MIT, free and open-source.** Everything that runs on your machine costs nothing and needs no account: styling and

## 星数曲线

```mermaid
xychart-beta
    title "perso-ai/perso-dubbing-plugin 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-22", "2026-12-24"]
    y-axis "stars" 39 --> 42
    line [40, 41, 41]
```

2026-11-25 40 → 2026-12-24 41（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `59f6ebfc984c` · [字段定义](../../DATASET.md)*
