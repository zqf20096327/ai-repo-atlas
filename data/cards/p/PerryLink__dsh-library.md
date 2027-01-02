# PerryLink/dsh-library

⭐ 37 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 组织维护 · 中文 README

**为 DeepSeek Harness 提供可核验引用的本地文档知识库插件**

DeepSeek Harness 的社区插件，将本地 Markdown、纯文本、PDF 与 docx 文档导入为带 [n] 引用编号的检索库：滑窗切片后写入宿主存储域（JSON/SQLite），检索融合 BM25 与语义 RRF、MMR 多样性重排、相关性过滤与中段丢失规避，并提供引用逐条核验（library_cite_check）、删除残留探针与索引质量诊断。默认确定性哈希嵌入，零模型下载、零网络请求，可完全离线运行；也可切换 Ollama/OpenAI 兼容端点获取语义嵌入。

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

- library_search 混合检索：BM25+语义 RRF、MMR 重排与首尾锚定
- library_cite_check 对回答中 [n] 引用逐条输出有效/无效判定
- 默认哈希嵌入零下载零网络，支持切换 ollama/command/openai 后端
- library_remove 删除后用确定性签名探测并报告索引残留

## 适用场景

- 为本地 Markdown/PDF/Word 资料构建离线可核验的知识库
- 要求 agent 回答带 [n] 引用并逐条核验出处
- 检查删除文档后索引是否残留
- 诊断知识库切片分布与近似重复问题

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: DSH `>=0.4.0-rc.1 <0.5.0-0`（已验证 `0.4.1-alpha.1` PTC 默认模式） · Node `^24.22.3 || >=26.13.1` · Apache-2.0 · 社区插件，与 Deep
> L28: `dsh-library` 面向 DeepSeek Harness 提供开箱即用的本地文档知识库：按路径导入 `.md`、`.txt`、`.pdf` 与 `.docx` 文档，经滑窗切片与本地嵌入后写入宿主的 `dsh_libra
> L55: |**外部调用与费用**|`Free`（默认零网络请求；可选配本地 Ollama 或 OpenAI 兼容 `/embeddings` 端点）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-13", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 34 --> 38
    line [35, 36, 35, 36, 37, 37]
```

2026-12-03 35 → 2027-01-02 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `b675923d1469` · [字段定义](../../DATASET.md)*
