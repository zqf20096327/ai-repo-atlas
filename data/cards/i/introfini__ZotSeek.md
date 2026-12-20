# introfini/ZotSeek

⭐ 250 · TypeScript · 推送 2026-12-19 · [GitHub](https://github.com/introfini/ZotSeek) · 个人维护 · 中文 README

**Zotero 本地语义检索插件，内置供 AI agent 的 MCP 服务器**

作为 Zotero 插件运行的语义检索工具：用本地 Transformers.js 嵌入模型将文献转为向量索引，支持语义、关键词与 RRF 混合三种搜索模式，可定位匹配段落至 PDF 页码与段落。提供 4 个可选本地嵌入模型，并可选择 LM Studio、Ollama、llama.cpp 或 vLLM 作为本地推理服务器（OpenAI 兼容 API，仅限 localhost）。内置 MCP 服务器使 Claude Code 等 MCP 客户端可检索文献库并引用论文链接，完全本地、只读、默认关闭。检索与索引零网络请求，数据不离开本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 本地运行：推理在本机 CPU/GPU，无 API key、无订阅、无遥测
- 语义 + 关键词的 RRF 混合搜索，匹配段落可定位到 PDF 页码
- 内置 MCP 服务器，Claude Code 等 MCP 客户端可检索文献库
- 可选 LM Studio/Ollama/llama.cpp/vLLM 本地推理服务器（仅限 localhost，默认关闭）

## 适用场景

- 在个人 Zotero 文献库中按语义含义查找论文而非仅关键词
- 阅读 PDF 时选中文字，查找库中相关文献
- 让 Claude Code 等 MCP 客户端检索并引用本地文献库
- 离线或隐私敏感环境下做文献语义检索

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: Find similar papers by **meaning**, not just keywords. 100% local, no data leaves your machine. Now with a built-in 
> L17: - 🤖 **AI Agent Access (MCP)** - Let Claude Code and other MCP clients search your library, fully local and opt-in (

## 星数曲线

```mermaid
xychart-beta
    title "introfini/ZotSeek 星数(近 7 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-14", "2026-12-19", "2026-12-20"]
    y-axis "stars" 240 --> 251
    line [241, 243, 245, 247, 248, 250, 250]
```

2026-11-21 241 → 2026-12-20 250（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `38ea462caded` · [字段定义](../../DATASET.md)*
