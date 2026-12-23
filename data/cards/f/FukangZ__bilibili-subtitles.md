# FukangZ/bilibili-subtitles

⭐ 24 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/FukangZ/bilibili-subtitles) · 个人维护 · 中文 README

**给 AI Agent 的 B 站字幕下载与润色工具，输出可读 Markdown 全文**

为 AI Agent 提供 B 站视频字幕能力的工具集：搜索视频、读取自建收藏夹、下载已有字幕轨（不做音视频下载或语音转写），并可另起独立模型调用把原始字幕润色为带多级章节与原片时间点跳转链接的简体中文 Markdown 文章，外语字幕自动翻译。下载与搜索不调用大模型、零模型费用；提供 Pi 扩展、dsh 插件与通用 CLI + Skill 三种接入方式，使用前需手机 B 站 App 扫码登录以获取字幕与收藏夹的登录态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个工具覆盖搜索视频→下字幕→润色成文链路
- 下载与调研零模型费用，润色独立调用且不进入主对话上下文
- 润色生成多级章节与 [▶ 分:秒] 原片跳转链接
- Pi/dsh 原生扩展 + Claude Code/Codex/Cursor 通用 CLI + Skill

## 适用场景

- 长视频不想看完，让 Agent 把字幕整理成章节文章快速阅读
- 让 Agent 翻收藏夹筛选相关视频并对比多家方案
- 按关键词搜索 B 站视频下载字幕做主题调研
- 外语视频字幕润色时自动翻译为简体中文

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: 为了解决这些问题，我们开发了 **`bilibili-subtitles`**。它先为 AI Agent 赋予了两项核心能力——**下载 B 站原始字幕**和**按需润色成可读全文**：你可以让 Agent 把长视频的字幕整理成一篇
> L56: 针对不同的使用环境，项目提供两种接入方式：**Pi Agent** 与 **DeepSeek Harness（dsh）** 提供原生扩展 / 插件（安装后直接复用当前会话模型）；**Claude Code、Codex、Cursor
> L104: 插件向 Agent 提供了 **5 个工具**（CLI 也对应同名子命令），覆盖“找视频 → 下字幕 → 润色成文”的完整链路：

## 星数曲线

```mermaid
xychart-beta
    title "FukangZ/bilibili-subtitles 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 23 --> 25
    line [24, 24]
```

2026-12-21 24 → 2026-12-23 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9739b33f2b5b` · [字段定义](../../DATASET.md)*
