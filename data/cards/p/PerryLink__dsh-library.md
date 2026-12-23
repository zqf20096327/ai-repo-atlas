# PerryLink/dsh-library

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-library) · [官网](https://www.npmjs.com/package/dsh-library) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供本地文档知识库与引用核验的插件**

面向 DeepSeek Harness 的社区插件：导入本地 Markdown/文本/PDF/Word 文档，经滑窗切片与嵌入写入宿主存储域（JSON/SQLite 后端）；检索融合 BM25 与语义打分、MMR 多样性重排、相关性阈值过滤与中段规避，返回带 [n] 标记的结果页，并配套逐条引用核验与删除残留探测。默认零模型下载、零网络请求，可在完全离线环境运行，可选配 Ollama 或 OpenAI 兼容嵌入端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 混合检索管线：BM25+RRF 融合、MMR 重排、中段丢失规避、最强切片钉首尾
- library_cite_check 对回答中的 [n] 引用逐条输出有效/无效判定
- library_remove 用确定性签名探测残留索引并如实报告
- 默认确定性哈希嵌入，零模型下载、零网络请求

## 适用场景

- 把本地文档变成 agent 可检索、带引用编号的知识库
- 核验 agent 回答中每条 [n] 引用是否有出处
- 在完全离线环境构建可审计的检索库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: DSH `>=0.3.0-rc.4 <0.4.0-0`（已验证 `v0.3.0-rc.4`） · Node `>=24.9.0 <25` · Apache-2.0 · 社区插件，与 DeepSeek 官方无关 · 简体中文 | E
> L22: `dsh-library` 面向 DeepSeek Harness 提供开箱即用的本地文档知识库：按路径导入 `.md`、`.txt`、`.pdf` 与 `.docx` 文档，经滑窗切片与本地嵌入后写入宿主的 `dsh_libra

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `94fc63935057` · [字段定义](../../DATASET.md)*
