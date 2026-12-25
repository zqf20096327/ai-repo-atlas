# tvcnet/social-toolkit

⭐ 19 · JavaScript · 推送 2026-12-24 · [GitHub](https://github.com/tvcnet/social-toolkit) · [官网](https://www.reddit.com/r/tvcnet/comments/1rummzc/tvcnet_socialtoolkit_made_for_tvcnet_website/) · 组织维护

**浏览器内运行的社交媒体帖子 AI 生成工具，面向非营利组织与小企业**

单一 HTML 文件构成的浏览器端社媒内容起草工具：以 5 W's 框架输入上下文，调用用户自选的 AI 提供商生成符合 7 个平台字符限制与写作风格的帖子，附内容日历、CSV 导出与意图 URL 直发按钮。无后端、无数据库，API 密钥与草稿存于浏览器本地存储；不代发帖，发布需自行复制或导出到第三方工具。支持 Claude、OpenAI、Gemma 及本地 Ollama 四类提供商，Ollama 路径可完全离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 4 类 AI 提供商（Claude、GPT、Gemma 3、本地 Ollama），可随时切换
- 覆盖 7 个平台的字符限制与写作风格模板
- 全部 4 个提供商支持图片上传的视觉分析
- 单 HTML 文件、无后端，数据与 API 密钥仅存浏览器本地

## 适用场景

- 为非营利组织按平台格式批量起草宣传帖子
- 小企业规划内容日历并导出 CSV 到排期工具
- 用本地 Ollama 在离线环境下生成社媒文案

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L20: Built on the 5 W's Framework (Who, What, Where, Why, When), SocialToolkit transforms your raw context into polished
> L45: |Multi-AI Support|Claude 3.5 Haiku, GPT-5 Nano, Gemma 3 27B, and local Ollama models|
> L115: Click Generate Post. Your AI-written post appears in the preview pane. Copy it, edit it, or add it directly to you

## 星数曲线

```mermaid
xychart-beta
    title "tvcnet/social-toolkit 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a42570cf26cc` · [字段定义](../../DATASET.md)*
