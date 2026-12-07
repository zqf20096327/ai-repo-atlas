# yushi-javatoai/ai-web-ppt-maker

⭐ 12 · JavaScript · MIT · 推送 2026-08-31 · [GitHub](https://github.com/yushi-javatoai/ai-web-ppt-maker) · 个人维护 · 中文 README

**给文案作者用 AI 把长文案拆解成网页 PPT**

基于 Node.js + Express 的 Web 应用：用户粘贴长文案，后端调用 OpenAI 兼容协议的大模型，通过 SSE 逐 token 流式拆解为 6~12 页、7 种版式的结构化 PPT，前端实时展示生成进度；生成结果可在网页全屏演示（键盘/触摸翻页），支持 4 套配色主题切换与一键导出双击即可放映的独立 HTML 文件。默认配置指向 DeepSeek 接口，通过环境变量配置接口地址、模型与 API Key；文案与生成结果自动保存到 localStorage 以便断点续用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SSE 流式生成：逐页解析并实时推送，前端显示进度且可随时停止
- 容错解析器处理不规范模型输出，失败时自动以更严格提示词重试
- 导出内联渲染引擎与样式的独立 HTML，无需服务器即可放映
- 7 种版式、4 套主题、多端自适应布局

## 适用场景

- 把长篇文章快速转成可在线演示的网页 PPT
- 生成后导出独立 HTML 分享给他人放映
- 在无大模型开发环境下演示 AI 流式生成流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: 把一段长文案粘贴进来，AI 大模型自动把它拆解成一份多页网页 PPT：
> L14: - **长文一键拆解**：后端调用 OpenAI 兼容协议大模型，将长文案重构为 6~12 页结构化 PPT（封面 / 章节 / 要点 / 数据指标 / 双栏对比 / 金句 / 结尾等 7 种版式）。
> L29: |AI|OpenAI 兼容协议 `POST /chat/completions`（stream: true），原生 fetch 解析 SSE|

## 星数曲线

```mermaid
xychart-beta
    title "yushi-javatoai/ai-web-ppt-maker 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-05 12 → 2026-12-07 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dc7fbceda6a9` · [字段定义](../../DATASET.md)*
