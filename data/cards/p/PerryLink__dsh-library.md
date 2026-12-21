# PerryLink/dsh-library

⭐ 35 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 个人维护 · 中文 README

**DeepSeek Harness 的本地文档知识库插件：带引用编号可核验**

面向 DeepSeek Harness 宿主的社区插件，将本地 Markdown、纯文本、PDF 与 Word 文档导入为 agent 可查询的知识库。library_add 按路径读入、滑窗切片并写入宿主 dsh_library 存储域；library_search 用 BM25+语义倒数排名融合、MMR 多样性重排、相关性过滤与首尾钉置，返回带 [n] 来源标记的结果页并可注入 agent。library_cite_check 逐条核验引用，library_remove 用签名探针复查清除残留。默认内置确定性哈希嵌入，零模型下载、零网络请求；可选 Ollama、OpenAI 兼容端点或外部子进程作为嵌入后端。安装依赖 dsh CLI（Node ^22.19 || >=24）。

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

- BM25+语义 RRF 融合检索，带 MMR 多样性重排与中段丢失规避
- library_cite_check 用模糊词面+语义相似度双重核验 [n] 引用
- library_remove 清除验证探针，残留即报告而非假定成功
- 默认零模型下载、零网络请求，内置确定性哈希嵌入

## 适用场景

- 让 agent 回答时引用本地文档并逐条核验引用真实性
- 在无网络、无模型下载的本地环境中建文档检索库
- 检查知识库切片大小分布、重复切片与检索质量信号
- 删除文档后验证索引确实清干净

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的本地文档知识库：按路径导入、滑窗切片、本地嵌入，混合检索返回带、`[n]` 标记的结果页，引用和删除都有可验证的落点。
> L34:  社区插件，与 DeepSeek 官方无关。唯一仓库：<https://github.com/PerryLink/dsh-library>（Gitee 为镜像）。
> L42: `dsh-library` 把你的 Markdown、纯文本、PDF 与 Word 文档变成 agent 可查询的本地知识库。`library_add` 按路径读入文档（PDF/docx 先抽取文本）、做滑窗切片并写入宿主的 `d

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-21"]
    y-axis "stars" 30 --> 37
    line [31, 32, 33, 34, 35, 36, 35, 35]
```

2026-11-22 31 → 2026-12-21 35（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c0841aca5cce` · [字段定义](../../DATASET.md)*
