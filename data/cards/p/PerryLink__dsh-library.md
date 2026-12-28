# PerryLink/dsh-library

⭐ 36 · JavaScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 组织维护 · 中文 README

**DeepSeek Harness 的本地文档知识库插件：带引用编号可逐条核验**

面向 DeepSeek Harness 的社区插件，将本地 Markdown、纯文本、PDF 与 Word 文档切片、嵌入后写入宿主存储域，提供 BM25+语义 RRF 混合检索、MMR 多样性重排、相关性过滤与中段丢失规避，返回带 [n] 来源标记的结果页并注入 agent；配套 library_cite_check 引用逐条核验与 library_remove 删除残留探针。默认确定性哈希嵌入，零模型下载、零网络请求，可完全离线运行；可通过 Ollama 或 OpenAI 兼容端点升级语义嵌入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25+语义 RRF 混合检索、MMR 重排与中段丢失规避（最强切片钉在首尾）
- library_cite_check 对回答中的 [n] 引用逐条输出有效/无效判定
- 默认确定性哈希嵌入，零模型下载、零网络请求，离线可用
- library_remove 用确定性签名探测删除后索引残留

## 适用场景

- 把本地 Markdown/PDF/Word 资料导入 agent 作为可核验检索库
- 要求回答带 [n] 引用编号并逐条校验出处
- 离线环境下构建本地文档知识库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L24: `dsh-library` 面向 DeepSeek Harness 提供开箱即用的本地文档知识库：按路径导入 `.md`、`.txt`、`.pdf` 与 `.docx` 文档，经滑窗切片与本地嵌入后写入宿主的 `dsh_libra
> L51: |**外部调用与费用**|`Free`（默认零网络请求；可选配本地 Ollama 或 OpenAI 兼容 `/embeddings` 端点）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-28"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 35, 36]
```

2026-11-29 33 → 2026-12-28 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a5e02fa13517` · [字段定义](../../DATASET.md)*
