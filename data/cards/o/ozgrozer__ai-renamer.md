# ozgrozer/ai-renamer

⭐ 2,146 · JavaScript · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/ozgrozer/ai-renamer) · [官网](https://airenamer.app) · 个人维护

**基于本地或云端 AI 模型按内容批量重命名文件的 Node.js CLI**

Node.js 命令行工具，读取图片、相机原始格式、视频、音频、PDF、办公文档、邮件、代码与文本的内容，交由 AI 模型生成文件名。支持 Ollama 与 LM Studio 本地模型，以及 OpenAI、OpenRouter、Google AI Studio 或任何 OpenAI 兼容服务器。提供 --dry-run 预览、--apply 按计划执行、--undo 回滚、名称模板字段、目录监听（--watch）与按规则归类子文件夹。重命名视频和音频需 ffmpeg；本地运行推荐 16 GB 内存与 8 GB VRAM。另有桌面应用。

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

- 读取多类文件内容（图片/视频/音频/PDF/邮件等）交由 AI 命名
- 支持 Ollama、LM Studio 本地模型及 OpenAI 兼容 API
- dry-run 预览、计划应用（--apply）与日志回滚（--undo）
- 名称模板可自定义字段并可保存复用

## 适用场景

- 批量整理下载目录里的截图和文件
- 按日期、公司、金额等字段统一重命名发票和收据
- 监听文件夹自动重命名新增文件
- 离线环境下用本地模型整理照片和视频

## 场景标签

 · 领域:文件管理/自动化工具

## 证据(README 行号)

> L3: A Node.js CLI that renames your files by what is in them. It reads images, videos, audio, PDFs, office documents, eb
> L47: - Ollama or LM Studio with a model. Pick a vision model (like `gemma3`, `qwen2.5vl` or `llava`) to rename images an
> L51: To rename videos and audio files you also need ffmpeg.

## 星数曲线

```mermaid
xychart-beta
    title "ozgrozer/ai-renamer 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2133 --> 2147
    line [2134, 2135, 2137, 2139, 2140, 2141, 2142, 2143, 2144, 2146, 2146]
```

2026-11-30 2,134 → 2026-12-28 2,146（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8f8044d6647c` · [字段定义](../../DATASET.md)*
