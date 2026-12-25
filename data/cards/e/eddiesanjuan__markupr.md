# eddiesanjuan/markupr

⭐ 19 · Rust · MIT · 推送 2026-11-20 · [GitHub](https://github.com/eddiesanjuan/markupr) · [官网](https://markupr.com/) · 个人维护

**给 AI 编码代理提供屏幕与语音反馈的 macOS 录制工具**

v3 为 Rust 重写版：按热键录制屏幕视频、系统音频、麦克风讲述与点击/按键事件，可选在调试浏览器中捕获控制台与网络日志；停止后在本地生成包含 SUMMARY.md、关键帧、点击裁剪图与提示词的上下文包（pack）。配置本地 Whisper 模型与 ffmpeg 后附带时间戳转录，未配置则跳过语音部分。以 CLI、菜单栏应用和 MCP 服务器形式提供，捕获与处理全部本地完成、不上传数据包，需 macOS 15 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕+语音+点击事件统一录制为结构化 Markdown 上下文包
- 本地 Whisper 转录与 ffmpeg 音频/帧处理，全程不上传
- 提供 MCP server、CLI 与菜单栏应用三种使用形态
- doctor 命令检查权限、工具与模型路径

## 适用场景

- 向 AI 编码代理描述界面问题并附上截图与转录
- 录制浏览器中可复现的 bug 并捕获控制台/网络日志
- 录制后生成提示词直接粘贴给 Claude Code 或 Cursor

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: markupR v3 is a complete Rust rewrite for giving an AI coding agent feedback from your Mac.
> L4: **Just record, talk, and point or click. Marking is optional.** When you stop, markupR writes a local pack. Open `SU

## 星数曲线

```mermaid
xychart-beta
    title "eddiesanjuan/markupr 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `84d932dca380` · [字段定义](../../DATASET.md)*
