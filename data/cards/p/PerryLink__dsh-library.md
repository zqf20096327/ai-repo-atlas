# PerryLink/dsh-library

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 个人维护 · 中文 README

**DeepSeek Harness 的本地文档知识库插件：带引用可核验的检索**

面向 DeepSeek Harness（>=0.4.0-rc.1）的社区插件，将本地 .md/.txt/.pdf/.docx 导入为带 [n] 引用编号的检索库：滑窗切片后写入宿主 dsh_library 存储域（JSON/SQLite），检索时融合 BM25 与语义 RRF、MMR 多样性重排、相关性过滤与中段丢失规避。默认零模型下载零网络请求（确定性哈希嵌入），可选配本地 Ollama 或 OpenAI 兼容嵌入端点。配套 library_cite_check 引用核验、library_diagnose 索引诊断与 library_remove 清除残留探针。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索管线：BM25+语义 RRF、MMR 重排、相关性阈值过滤、中段丢失规避
- 默认零模型下载零网络请求，内置确定性哈希与词法数学引擎可完全离线运行
- library_cite_check 对回答中的 [n] 引用逐条输出有效/无效判定
- library_remove 用确定性签名探测删除残留并如实报告

## 适用场景

- 把本地 Markdown/PDF/Word 资料导入 agent 可检索的知识库
- 要求 agent 回答带 [n] 引用并逐条核验出处
- 审计知识库索引质量与删除是否彻底

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: DSH `>=0.4.0-rc.1 <0.5.0-0`（已验证 `v0.4.0-rc.1`） · Node `>=24.9.0 <25 || >=26.13.1` · Apache-2.0 · 社区插件，与 DeepSeek 官方
> L28: `dsh-library` 面向 DeepSeek Harness 提供开箱即用的本地文档知识库：按路径导入 `.md`、`.txt`、`.pdf` 与 `.docx` 文档，经滑窗切片与本地嵌入后写入宿主的 `dsh_libra
> L61: - **高质量混合检索**：`library_search` 默认采用 **BM25 + 语义倒数排名融合（RRF）**、可审计的中英查询桥、MMR 多样性重排、相关性阈值过滤与**中段丢失规避**（最强切片钉在首尾）；`inje

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-28", "2026-12-31"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 35, 36, 37]
```

2026-12-01 33 → 2026-12-31 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f920087e1352` · [字段定义](../../DATASET.md)*
