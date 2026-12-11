# ozgrozer/ai-renamer

⭐ 2,140 · JavaScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/ozgrozer/ai-renamer) · [官网](https://airenamer.app) · 个人维护

**读取文件内容并让 AI 模型生成新文件名的 Node.js CLI**

命令行工具：读取图片、相机原始格式、视频、音频、PDF、Office 文档、邮件、代码和文本文件，将内容交给 AI 模型生成文件名。支持 Ollama、LM Studio 本地模型及 OpenAI、OpenRouter、Google AI Studio 等 OpenAI 兼容 API。提供 dry-run 预览、逐文件确认、CSV 日志与 --undo 回滚、名称模板（{date}/{company}/{amount} 等字段）、--watch 持续监听文件夹、glob/正则模式过滤。音频转写依赖外部 speech-to-text 服务；视频和音频处理需 ffmpeg。需要 Node.js 22.13+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 9 类文件格式（含相机 raw、eml 邮件、电子书）生成名称
- 支持 Ollama/LM Studio 本地模型与多种 OpenAI 兼容 API
- dry-run→apply 两步改名、CSV 日志、--undo 回滚
- 名称模板支持自定义字段与保存复用

## 适用场景

- 批量整理发票、收据等按统一模板命名
- 重命名照片和视频使名称反映内容
- 用 --watch 自动命名新下载的文件
- 改名前用 dry-run 预览并可一键撤销

## 场景标签

 · 领域:文件管理/自动化工具

## 证据(README 行号)

> L3: A Node.js CLI that renames your files by what is in them. It reads images, videos, audio, PDFs, office documents, eb
> L47: - Ollama or LM Studio with a model. Pick a vision model (like `gemma3`, `qwen2.5vl` or `llava`) to rename images an
> L126: ## Providers

## 星数曲线

```mermaid
xychart-beta
    title "ozgrozer/ai-renamer 星数(近 6 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2133 --> 2141
    line [2134, 2135, 2137, 2139, 2140, 2140]
```

2026-11-30 2,134 → 2026-12-11 2,140（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `669137a59110` · [字段定义](../../DATASET.md)*
