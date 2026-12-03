# introfini/ZotSeek

⭐ 247 · TypeScript · 推送 2026-12-02 · [GitHub](https://github.com/introfini/ZotSeek) · 个人维护 · 中文 README

**给 Zotero 用户的本地语义文献搜索插件，带 MCP 服务**

以 Zotero 插件形式提供：将文献库的标题、摘要、PDF 全文与笔记用本地嵌入模型索引，支持语义检索、与 Zotero 关键词检索经 RRF 融合的混合检索、右键查找相似文献、PDF 划词搜索及最多 4 条查询的 AND/OR 组合。默认模型约 130MB 随插件捆绑，推理在本机 CPU/GPU 完成，检索与索引阶段无网络请求。内置可选 MCP 服务器，Claude Code 等 MCP 客户端可只读搜索文献库并返回定位到 PDF 页的引用；另提供 REST API 供其他插件调用。UI 提供英文与中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Transformers.js 嵌入索引，默认模型捆绑，无 API key、无云端请求
- 语义与关键词混合检索（RRF 融合），结果可定位到 PDF 页与段落
- 内置 opt-in MCP 服务器与 REST API（/zotseek/search 等端点）
- 4 个可选本地嵌入模型，可接 LM Studio/Ollama/llama.cpp/vLLM 本地推理服务

## 适用场景

- 在 Zotero 里用自然语言按含义查找文献
- 读 PDF 时选中一段文字找相关研究
- 让 Claude Code 等 agent 搜索并引用本地文献库
- 多主题交集检索（如机器学习 AND 医疗 AND 伦理）

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L1: # ZotSeek | AI-Powered Semantic Search & MCP Server for Zotero
> L15: - 🔒 **100% Local** - No data sent to cloud, works completely offline
> L17: - 🤖 **AI Agent Access (MCP)** - Let Claude Code and other MCP clients search your library, fully local and opt-in (

## 星数曲线

```mermaid
xychart-beta
    title "introfini/ZotSeek 星数(近 11 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 234 --> 248
    line [237, 238, 239, 235, 239, 240, 241, 243, 245, 247, 247]
```

2026-10-31 237 → 2026-12-03 247（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `80740784338d` · [字段定义](../../DATASET.md)*
