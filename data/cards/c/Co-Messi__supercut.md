# Co-Messi/supercut

⭐ 30 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Co-Messi/supercut) · [官网](https://supercut-five.vercel.app) · 个人维护

**给开发者的 Web 应用宣传片生成 CLI：自动拍摄真实应用出电影感视频**

supercut 是一个 TypeScript 编写的 CLI 与 agent 技能，将运行中的 Web 应用拍成最长 60 秒的宣传视频。工作流分五阶段：读取源码并爬取应用选取亮点（LLM）、生成经 schema 校验的拍摄脚本、确定性浏览器逐帧录制、确定性加可选视觉质检、电影级合成渲染；各阶段输出 JSON 工件，可中断续做。generate 需 LLM API key、Playwright Chromium 与 ffmpeg；record/render 可无 key 运行。带破坏性控件过滤与 SSRF 防护，默认逐动作确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段流水线（analyze/script/record/qc/render），各阶段输出可编辑 JSON 工件
- 驱动真实浏览器拍摄实际应用，逐帧捕获并合成电影级镜头与字幕
- agent 技能路径无 API key（npx skills add，agent 作为导演）
- 破坏性控件标签过滤、SSRF 防护与 LLM token 用量上限

## 适用场景

- 为产品发布制作 60 秒宣传片，无需人工录制剪辑
- 给开源应用在本地副本上生成演示视频
- 用编码 agent 自动化从脚本到成片的视频流程

## 场景标签

`浏览器自动化` `视频生成` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Point an AI director at your live app. Get a cinematic 60 second launch video.
> L79:  your app URL ──▶ 1 analyze   read the source + crawl the app, pick the money moments (LLM)
> L23: Then ask: "make a launch video of my app running on localhost:3000". Your agent is the director: it reads your app,

## 星数曲线

```mermaid
xychart-beta
    title "Co-Messi/supercut 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 28, 29, 30, 30]
```

2026-12-04 25 → 2027-01-02 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `58f091d99b71` · [字段定义](../../DATASET.md)*
