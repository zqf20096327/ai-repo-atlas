# affromero/kin3o

⭐ 31 · TypeScript · 推送 2026-12-30 · [GitHub](https://github.com/affromero/kin3o) · [官网](https://kin3o.com) · 个人维护

**开发者在终端用自然语言生成 Lottie 动画的 CLI**

面向开发者的命令行工具：将自然语言提示转换为可播放的 Lottie JSON 动画及交互式 dotLottie 状态机，通过用户已有的 Claude 或 Codex 订阅调用 AI。支持静态与交互两种生成模式、动效人格预设、设计 tokens、浏览器实时预览，并可调用 LottieFiles 市场搜索、下载（122K+ 动画）与发布。导出 MP4/WebM/GIF 需系统装有 Chrome/Chromium 与 FFmpeg；构建分支要求 Node.js 22.12.0+，已发布版本支持 Node 18。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成 Lottie JSON 与交互式 dotLottie 状态机（hover/click/tap）
- 复用已有 Claude/Codex 订阅，支持 claude-code/codex/anthropic 三种 provider
- 内置 LottieFiles 市场搜索、下载与发布工作流
- 导出管线：headless Chrome 逐帧捕获 + FFmpeg 转 MP4/WebM/GIF

## 适用场景

- 在前端/移动项目中快速生成 loading 与微交互动画
- 从命令行为 React/lottie-web/lottie-ios 提供 Lottie 素材
- 生成带状态机的交互式按钮动画并发布到 LottieFiles

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L14: AI-powered Lottie animation generator. Turns natural language prompts into valid, playable Lottie JSON and interact
> L30: |**kin3o**|Developers who want animations from their terminal|CLI-first, uses your existing AI subscription, open s

## 星数曲线

```mermaid
xychart-beta
    title "affromero/kin3o 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-19", "2027-01-02"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-12-04 29 → 2027-01-02 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `467b264195f2` · [字段定义](../../DATASET.md)*
