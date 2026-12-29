# duanqy1995/juxta

⭐ 15 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/duanqy1995/juxta) · [官网](https://chromewebstore.google.com/detail/anolamdhnhmfkkhoioapcgkliphnbdkh?utm_source=github&utm_medium=repo_about) · 个人维护 · 中文 README

**开源双语翻译 Chrome 扩展：网页/PDF/视频字幕/论文阅读**

Manifest V3 架构的 Chrome/Edge 浏览器扩展，提供网页双语对照翻译、本地与在线 PDF 并排双语视图、YouTube 与 Netflix 双语字幕（复用播放器已加载字幕并支持 SRT 导出），以及 arXiv HTML 论文的阅读钩子（章节摘要、表格 Markdown 分析、定理解释）与多模态图表解释。无需注册即可使用内置免费翻译引擎，接入自有 API key 或本地 Ollama 解锁 LLM 与视觉模型能力；API key 存储在绑定端点 origin 的 IndexedDB 中，无后端与遥测。安装途径包括应用商店、Releases 预构建 zip 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- arXiv HTML 阅读钩子：章节摘要、表格 Markdown、定理/伪代码解释、多模态图表翻译
- 本地 file:// 与在线 PDF 的并排双语视图，公式图表保留，支持 Markdown 导出
- YouTube/Netflix 双语字幕复用已加载字幕，AI 分句、可搜索转写侧栏与 SRT 导出
- 内置免费引擎 + BYOK 多协议接入（OpenRouter/DeepSeek/OpenAI/Claude/Gemini/本地 Ollama）

## 适用场景

- 阅读英文网页与 Hugging Face/GitHub 技术文档时做双语对照
- 翻译本地或在线论文 PDF 并让 AI 解释图表
- 观看 YouTube/Netflix 时显示双语字幕并导出 SRT
- 用本地 Ollama 模型做离线翻译，数据不出本机

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L23: |🔬 **AI Paper Companion (Unique)**|Subtle inline hooks on `arxiv.org/html/*` to **summarize sections, analyze table
> L27: |🔌 **Free Built-in + Universal BYOK / Gateways**|Instant free Microsoft / Google / Chrome offline engines + **12 au
> L107: |Provider / Protocol|API Format|Vision Support|Key Required|Notes|

## 星数曲线

```mermaid
xychart-beta
    title "duanqy1995/juxta 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-29"]
    y-axis "stars" 4 --> 16
    line [5, 6, 11, 12, 13, 14, 15, 15]
```

2026-12-05 5 → 2026-12-29 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c6ba1170d85f` · [字段定义](../../DATASET.md)*
