# introfini/ZotSeek

⭐ 257 · TypeScript · 推送 2026-12-26 · [GitHub](https://github.com/introfini/ZotSeek) · 个人维护 · 中文 README

**Zotero 本地语义搜索插件，供研究者按含义查找文献**

Zotero 插件，将文献库索引进 768 维本地嵌入向量，支持按语义、关键词或 RRF 融合的混合检索，可对 PDF 选中文本反查相关文献、右键查找相似论文、最多 4 个查询以 AND/OR 组合。默认嵌入模型内置（约 130MB），推理全部在本机 CPU/GPU 完成，检索与索引零网络请求。内置只读 MCP 服务器供 Claude Code 等 MCP 客户端检索并引用到 PDF 页码，另提供 REST API 与插件 API。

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

- 100% 本地运行，检索与索引零网络请求，无需 API key
- 语义+关键词 RRF 混合搜索，段落级定位到 PDF 页码
- 内置只读 MCP 服务器与本地 REST API（/zotseek/search 等）
- 可选本地推理服务器（LM Studio/Ollama/llama.cpp/vLLM，仅限 loopback）

## 适用场景

- 在大量 Zotero 文献中按研究概念而非关键词找论文
- 读 PDF 时选中文本即查库内相关文献
- 让 Claude Code 等 MCP 客户端检索并引用自己的文献库
- 多主题交叉检索（如机器学习 AND 医疗 AND 伦理）

## 场景标签

`语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L3: Find similar papers by **meaning**, not just keywords. 100% local, no data leaves your machine. Now with a built-in 
> L16: - 🧠 **True Semantic Search** - Find papers by meaning, not just keywords
> L41: - 🌐 **REST API** - Other plugins and scripts can also call ZotSeek over HTTP on Zotero's local server (`/zotseek/se

## 星数曲线

```mermaid
xychart-beta
    title "introfini/ZotSeek 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-19", "2026-12-21", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 246 --> 258
    line [247, 248, 250, 252, 253, 254, 255, 256, 257, 257]
```

2026-12-04 247 → 2027-01-02 257（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `5be59a0f7fd6` · [字段定义](../../DATASET.md)*
