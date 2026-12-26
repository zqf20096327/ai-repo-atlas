# aiamblichus/haevn

⭐ 20 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/aiamblichus/haevn) · [官网](https://haevn.pages.dev/) · 个人维护

**把 9 个 AI 平台的对话归档到本地的 Chrome 扩展与 CLI**

HAEVN 是一个 Chrome Manifest V3 扩展（附 CLI），把 Claude、ChatGPT、Gemini、Poe、DeepSeek、Qwen、Grok、AI Studio、Open WebUI 等平台的对话同步为统一的本地归档，支持 Claude Code、Codex、Pi、OpenRouter 与 Markdown 片段的导入。数据存于浏览器 IndexedDB 与 OPFS，全文搜索基于 SQLite FTS5（WebAssembly）。归档采用 HAEVN.Chat 规范格式，保留分支对话、多模态内容与元数据。可选启用 AI 元数据（经任意 OpenAI 兼容端点，支持 Ollama/LM Studio）与 starmap 嵌入，默认不启用则不请求 AI 端点。扩展尚未上架 Chrome 商店，需从 Release 加载或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 9 个平台同步对话、另支持 5 类文件来源导入
- SQLite FTS5 全文搜索，消息级匹配与流式结果
- HAEVN.Chat 格式保留分支树、多模态内容与模型信息
- CLI 支持检索、备份恢复与按平台健康检查

## 适用场景

- 把散落在多个 AI 平台的对话集中备份到本地
- 跨平台全文搜索历史对话
- 定期无人值守备份归档并在需要时完整恢复
- 给对话自动生成标题、分类与关键词便于浏览

## 场景标签

 · 领域:浏览器扩展/数据归档

## 证据(README 行号)

> L5: A Chrome extension and CLI that keep your AI conversations from nine web platforms, and five more file-based sources
> L76: - **Auto-generate**: Titles, descriptions, synopses, categories, and keywords via any OpenAI-compatible LLM. Each c
> L92: HAEVN is not on the Chrome Web Store yet.

## 星数曲线

```mermaid
xychart-beta
    title "aiamblichus/haevn 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-24", "2026-12-26"]
    y-axis "stars" 16 --> 21
    line [17, 19, 20, 20]
```

2026-11-27 17 → 2026-12-26 20（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d79f2e38235f` · [字段定义](../../DATASET.md)*
