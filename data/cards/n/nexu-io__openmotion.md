# nexu-io/openmotion

⭐ 20,665 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/nexu-io/openmotion) · [官网](https://open-design.ai/motion/) · 组织维护

**开源视频动效工作室：用 agent 将参考视频重建为可编辑的品牌动画**

OpenMotion 定位为 Claude Motion 与 CapCut 的开源替代，以 HTML/CSS/JS 描述场景、排版、转场与时长，将参考视频或社媒链接经 agent 拆解后重建为可编辑项目，并在 Studio 时间线中修改后渲染 MP4。采用 BYOA/BYOK 模式：用户在本地 agent 中用自己的 API key 运行，支持 22 个本地 agent 与 Motion.md（Markdown 格式的镜头/时长描述）。可通过 OpenDesign Cloud、桌面安装包（macOS/Windows）、ChatGPT Marketplace 或 Skills CLI 安装；npm 本地安装路径标注为 legacy 存档。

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

- 用 HTML/CSS/JS 编写视频场景，同一项目在 Studio 编辑并渲染 MP4
- 支持 22 个本地 agent（Claude Code、Codex CLI 等）的 BYOA/BYOK 模式
- Motion.md 格式描述镜头顺序、时长与转场
- 云端托管 Super Agent 可免本地 Node.js/FFmpeg/API key 配置

## 适用场景

- 把参考视频换成自己的品牌素材后重新制作
- 为 YouTube Shorts/Reels/TikTok 生成竖版动效视频
- 用 agent 修改旁白、字幕或结尾后重新渲染 MP4
- 导入 HyperFrames 项目 ZIP 继续编辑

## 场景标签

`编码 Agent` `视频生成` · 领域:编码与开发

## 证据(README 行号)

> L26: OpenMotion is a **full-stack agentic video** studio and an **open-source alternative to Claude Motion and CapCut**.
> L29: - 🔑 **BYOA — Bring Your Own Agent. BYOK — Bring Your Own Keys.** OpenMotion is free and open source. Recreate video
> L247: **Code video with HTML.** OpenMotion uses HTML, CSS and JavaScript to describe scenes, typography, layout, transit

## 星数曲线

```mermaid
xychart-beta
    title "nexu-io/openmotion 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 14705 --> 21206
    line [15246, 15713, 16322, 16700, 16932, 17201, 17548, 17910, 18265, 18525, 18735, 18872, 18976, 19108, 19425, 19564, 19671, 19747, 19837, 19943, 20010, 20190, 20286, 20352, 20451, 20558, 20665]
```

2026-11-24 15,246 → 2026-12-23 20,665（+5,419）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a9ff53517143` · [字段定义](../../DATASET.md)*
