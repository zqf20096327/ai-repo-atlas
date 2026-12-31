# Anatomik5/codetovideo

⭐ 17 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Anatomik5/codetovideo) · 个人维护

**开发者用 AI 规划+Playwright 录制，把 Web 应用提示词转成演示/宣传视频**

CTV 读取代码仓库与提示词，由 LLM 生成场景规划（标题、字幕、节奏、配色），用 Playwright 驱动真实应用录制画面，再由 FFmpeg 与 Remotion 拼装输出 MP4，可选英文/俄文 Silero 本地配音。提供 Electron 桌面应用与 CLI 两种形态，支持 480p–4K、多种画幅、逐场景非破坏性编辑。要求 Node.js 22.22.2+，本地路径使用 Ollama 运行小模型，也可接入 OpenAI 兼容端点；当前为 alpha 状态，无已发布安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- AI 只做导演，画面为真实应用录制，Playwright 基于 DOM/ARIA 语义操作
- 支持 Ollama 本地模型离线生成， setup 后无云、无遥测
- Silero 英/俄配音离线合成，四种声音可切换
- 会话保存为可编辑场景，支持改标题或重拍单个场景

## 适用场景

- 给自己的 Web 产品一键生成演示或宣传视频
- 为内部/私有应用在离线环境录制演示
- 不学视频剪辑就把功能流程展示出来
- 录制后修改某个场景文字或重拍而不重录全片

## 场景标签

`浏览器自动化` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Turn a real web app into a demo or promo video.** Describe the workflow, and CTV records it in a browser, adds cap
> L28: - Your LLM reads the repo and your prompt and writes a *plan*: scenes, titles, captions, pacing, colors.
> L29: - Everything you see on screen is a **real recording of your real app**, driven by Playwright through ordinary DOM 

## 星数曲线

```mermaid
xychart-beta
    title "Anatomik5/codetovideo 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-17", "2026-12-30", "2026-12-31"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-12-02 14 → 2026-12-31 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c22ca96e5183` · [字段定义](../../DATASET.md)*
