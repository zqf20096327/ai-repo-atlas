# mrdainami/3d-webpage-kit

⭐ 11 · HTML · 推送 2026-08-20 · [GitHub](https://github.com/mrdainami/3d-webpage-kit) · 个人维护

**用 Claude Code 从提示词生成 Apple 风格 3D 滚动产品页的工具包**

一套面向产品落地页的网页套件：包含设计系统（brand/tokens.css）、可复用页面区块（sections/）、滚动引擎（scroll-sequence.js/.css）以及编码为 skill 的生成管线（生成→抠图→滚动接线）。在 Claude Code 中打开仓库，通过自然语言完成品牌设定、页面构建与本地测试；AI 动画部分经由 scripts/kie.sh 调用 kie.ai 的图像/视频模型，需额外 API key 与 ffmpeg/rembg/cwebp。输出为无构建步骤的纯 HTML/CSS/JS，可部署到 Cloudflare 或任意静态托管；不需要 AI 动画时可跳过 kie key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从单条提示词生成滚动擦洗式 3D 产品页，纯 HTML/CSS/JS 无构建步骤
- 设计系统 + 可复用区块保证页面风格一致
- scroll-hero skill 编码了 storyboard→generate→matte→wire 管线
- scripts/kie.sh 提供 kie.ai REST 封装，无需 MCP 配置

## 适用场景

- 为产品生成带滚动动画 hero 的落地页
- 把现有品牌色与字体套用进页面生成流程
- 部署到 Cloudflare 免费托管上线产品页

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L38: > Just want pages, no AI animation? Skip the kie key. Everything except the animated
> L52: - **For the AI hero (optional):** a kie.ai key (in `.env`) + `ffmpeg`, `rembg`, `cwebp`
> L3: Build premium, **Apple-style scroll-scrubbed 3D product pages** with Claude Code — the whole

## 星数曲线

```mermaid
xychart-beta
    title "mrdainami/3d-webpage-kit 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-09 10 → 2026-12-26 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a297e07e60dd` · [字段定义](../../DATASET.md)*
