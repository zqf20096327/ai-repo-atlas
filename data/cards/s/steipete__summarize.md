# steipete/summarize

⭐ 6,898 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/steipete/summarize) · [官网](https://summarize.sh) · 个人维护

**开发者用的内容摘要 CLI：输入 URL/视频/播客即得要点**

一个从网页、PDF、图片、YouTube、播客及音视频文件提取干净文本并生成摘要的工具，提供 Node.js CLI 与 Chrome/Firefox 浏览器扩展两种形态。纯内容提取无需 API key；模型摘要通过配置的 provider 或已登录的编码 CLI 完成，支持 provider/model 命名与自动选择。提供 --json 自动化输出、幻灯片帧提取、ONNX 本地转写等路径；npm 包需 Node.js 24+，另有 Homebrew 独立构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多源输入：网页、PDF/图片、YouTube、播客、音视频
- 无需 API key 的 --extract 纯提取模式
- 多 provider 接入：API、OpenAI 兼容端点、Ollama、编码 CLI
- Chrome Side Panel / Firefox Sidebar 扩展与 CLI daemon 配对

## 适用场景

- 快速获取网页或长文的核心要点
- 给 YouTube 视频和播客生成文字摘要
- 用 --json 把摘要集成进自动化流水线
- 在浏览器侧边栏中与当前标签页内容对话

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: Summarize extracts clean text and produces summaries from web pages, files, YouTube videos, podcasts, and other audi
> L104: Model IDs use `provider/model` names. Summarize works with configured API providers, OpenAI-compatible endpoints, 

## 星数曲线

```mermaid
xychart-beta
    title "steipete/summarize 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 6724 --> 6913
    line [6739, 6789, 6795, 6799, 6800, 6807, 6823, 6844, 6860, 6866, 6867, 6870, 6874, 6875, 6874, 6877, 6881, 6884, 6885, 6889, 6895, 6896, 6898, 6898]
```

2026-11-07 6,739 → 2026-12-07 6,898（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5be65d9b879c` · [字段定义](../../DATASET.md)*
