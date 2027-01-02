# clipy-recorder/claude-watch-video

⭐ 1,155 · PowerShell · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/clipy-recorder/claude-watch-video) · [官网](https://clipy.online/ai-watch-videos) · 组织维护

**让 Claude Code 等 AI 编码代理观看并回答 YouTube/Loom/本地视频问题的插件**

为 Claude Code、Codex、Cursor 等 AI 编码代理提供 `/watch` 命令：YouTube 链接在本机抓取字幕，Loom 链接抓取转录文本，本地视频文件用设备端语音模型转录并抽取关键时刻截图，统一生成为 Markdown 格式的 AREC 文件，代理据此回答问题并给出可核验的时间戳引用。本仓库是安装套件（安装脚本、文档、测试），插件本体位于 Clipy 仓库；依赖 Node.js 18.17+，无需账号，可选 `--sync` 需 Clipy 账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将视频转为含时间戳转录与关键帧截图的 AREC Markdown 文件，供代理读取
- YouTube 字幕、Loom 转录与视频文件转录均在本机完成，无需登录
- 支持 Claude Code、Codex、Cursor、Windsurf、OpenCode 及 Gemini CLI 扩展
- 脱离代理也可用 npx @clipy/cli 将视频导入为 Markdown

## 适用场景

- 让编码代理按教程视频实现对应代码
- 把会议或评审录像转成带时间戳的要点与行动清单
- 根据用户提交的 bug 视频复现并定位问题

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L26: **Can Claude watch videos?** Not on its own: Claude Code can't open a YouTube link or play a video file. This
> L33: - Works in **Claude Code**, and with **Codex, Cursor, Windsurf and OpenCode**.
> L36: recorder (Apache-2.0). This repo is the setup kit: installers, docs and tests. The `/watch` plugin itself lives

## 星数曲线

```mermaid
xychart-beta
    title "clipy-recorder/claude-watch-video 星数(近 22 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 1270
    line [10, 20, 62, 88, 99, 429, 436, 437, 473, 501, 528, 709, 775, 789, 827, 928, 983, 985, 1121, 1154, 1156, 1156]
```

2026-12-10 10 → 2027-01-02 1,156（+1,146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `bbdcdb967a13` · [字段定义](../../DATASET.md)*
