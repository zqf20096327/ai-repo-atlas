# PerryLink/dsh-library

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 个人维护 · 中文 README

**DeepSeek Harness 的本地文档知识库插件：带引用编号检索与核验**

面向 DeepSeek Harness（>=0.3.0-rc.4）的社区插件，将本地 .md/.txt/.pdf/.docx 文档经滑窗切片与嵌入写入宿主 dsh_library 存储域（JSON/SQLite）。检索融合 BM25 与语义 RRF、MMR 多样性重排、相关性阈值过滤与中段丢失规避，返回带 [n] 标记结果并可注入 agent 上下文；配套 library_cite_check 逐条核验引用、library_remove 删除残留探测与 library_diagnose 索引诊断。默认哈希嵌入零下载零网络，可切换 ollama/openai 端点；不做 OCR，不支持旧版 .doc。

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

- BM25+语义 RRF 混合检索、MMR 多样性重排与中段丢失规避
- library_cite_check 对回答中的 [n] 引用逐条输出有效/无效判定
- 默认确定性哈希嵌入，零模型下载、零网络请求，完全离线可用
- library_remove 用确定性签名探测并如实报告删除残留

## 适用场景

- 给本地 Markdown/PDF/Word 资料建离线检索库供 agent 提问
- 要求 agent 回答附带 [n] 引用并逐条核验出处
- 检查知识库索引质量与文档删除是否残留

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L10: *Local document knowledge base for DeepSeek Harness: hybrid semantic+keyword search, MMR diversity re-ranking, cita
> L24: `dsh-library` 面向 DeepSeek Harness 提供开箱即用的本地文档知识库：按路径导入 `.md`、`.txt`、`.pdf` 与 `.docx` 文档，经滑窗切片与本地嵌入后写入宿主的 `dsh_libra

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-library 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-23"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 35, 36, 35, 35]
```

2026-11-24 32 → 2026-12-23 35（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dd88e2877034` · [字段定义](../../DATASET.md)*
