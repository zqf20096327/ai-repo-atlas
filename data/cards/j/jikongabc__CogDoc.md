# jikongabc/CogDoc

⭐ 21 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/jikongabc/CogDoc) · 个人维护 · 中文 README

**个人与团队的本地优先 RAG 知识与研究工作台**

基于 LangGraph 多智能体编排与 Rust（PyO3）核心的本地知识库控制台：对 PDF、Markdown、Office、表格、图像等多源文档做问答、结构化摘要与多文档对比，生成内容以版本化引用定位并由 Rust 校验器与可选语义门核验，不实引用会被拦截并重新生成。提供向量+BM25 混合检索（RRF 融合）、派生知识审核闭环、反馈驱动的检索调优与评测台账、Deep Research 工作区、细粒度 ACL/OIDC/SCIM。入口包括 Next.js Web 工作区、CLI、Streamlit 兼容客户端与 Debug 控制台；需 Python 环境、make native 编译本地扩展，Web 需 Node.js 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带可验证引用的问答，Rust 校验器拦截伪造文件/页码并自愈重生成
- 向量+BM25 混合检索与确定性 RRF 融合，中文 jieba-rs 分词
- 派生知识审核闭环与 trace_id 关联的反馈调优/评测台账
- 多知识库、分层记忆、细粒度 ACL 与 OIDC/SCIM 企业登录

## 适用场景

- 为团队文档库搭建带出处的问答系统
- 对多份文档按维度逐项对比并保留引用
- 把用户纠错与差评转化为待审核知识卡片
- 通过 Debug 控制台排查检索与引用链路

## 场景标签

`RAG` `文档问答` `知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L7: A local RAG knowledge-base console for individuals and teams, built on **LangGraph multi-agent orchestration** with 
> L13: - **Grounded QA with verified citations** — generation is constrained to retrieved document blocks; fabricated file

## 星数曲线

```mermaid
xychart-beta
    title "jikongabc/CogDoc 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-22"]
    y-axis "stars" 20 --> 23
    line [22, 21, 21]
```

2026-11-23 22 → 2026-12-22 21（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1ee3170fe27f` · [字段定义](../../DATASET.md)*
