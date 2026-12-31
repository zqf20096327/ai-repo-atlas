# nexu-io/openmotion

⭐ 21,786 · TypeScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/nexu-io/openmotion) · [官网](https://open-design.ai/motion/) · 组织维护 · 中文 README

**开源视频复刻工作室：上传参考视频，用 AI agent 重建为可编辑动效并导出 MP4**

以 HTML/CSS/JavaScript 描述场景、排版、转场与时机的视频创作工具：上传参考视频或粘贴社交视频链接后，本地 agent 拆解镜头并重建，缺失素材由图像/视频/音乐/语音模型生成，同一项目可在 Studio 编辑时间线并渲染 MP4。引入 Motion.md（Markdown 格式记录镜头顺序与转场）。提供 OpenDesign Cloud 托管路径（无需本地 Node.js/FFmpeg/API key）、macOS/Windows 桌面安装包、ChatGPT Marketplace 安装、Skills CLI 与源码运行方式，支持 22 个本地 agent，BYOK 使用自有 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 参考视频拆解重建为可编辑 HTML 项目，Studio 编辑并渲染 MP4
- Motion.md：Markdown 格式描述镜头顺序、时机与转场
- 支持 22 个本地 agent（Claude Code、Codex CLI 等）与 OpenDesign Cloud MCP 连接
- 集成 GPT Image 2.6、Seedance 2.5、Suno、Eleven v4 生成图像/视频/音乐/语音

## 适用场景

- 把参考视频用自有品牌素材和文案重制成自己的短视频
- 为 YouTube Shorts、Instagram Reels、TikTok 制作导出 MP4
- 在 agent 对话中让 AI 修改钩子、配音、字幕等视频元素
- 用 Motion.md 分享品牌片的逐镜头制作方式

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L30: OpenMotion is a **full-stack agentic video** studio and an **open-source alternative to Claude Motion and CapCut**.
> L33: - 🔑 **BYOA — Bring Your Own Agent. BYOK — Bring Your Own Keys.** OpenMotion is free and open source. Recreate video

## 星数曲线

```mermaid
xychart-beta
    title "nexu-io/openmotion 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17523 --> 22173
    line [17910, 18265, 18525, 18735, 18872, 18976, 19108, 19425, 19564, 19671, 19747, 19837, 19943, 20010, 20190, 20286, 20352, 20451, 20558, 20665, 20750, 20848, 20933, 21010, 21166, 21498, 21786]
```

2026-12-02 17,910 → 2026-12-31 21,786（+3,876）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `df572daa088d` · [字段定义](../../DATASET.md)*
