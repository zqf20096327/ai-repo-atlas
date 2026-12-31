# disi3r/MentorIA_GovDesk

⭐ 20 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/disi3r/MentorIA_GovDesk) · 组织维护

**市政公共服务智能问答与办事引导助手**

面向市政服务的开源助手：逐条索引法规条文，回答时标注引用的具体条款，无法规依据时拒绝回答并转人工；按流程逐步收集并校验办事数据，经市民确认与公务员复核后才提交。默认模式逐字引用条文，离线运行、零运行时依赖、无需 API key；语言模型可选，仅用于改写措辞且输出须引用检索条款才被采用。附哈希链审计日志与摩擦统计功能。当前为 alpha 状态，尚未在真实市政部署，内置演示市政为虚构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐条索引法规，每条回答标注引用条款，无依据即拒答
- 默认 BM25 检索离线运行，无需 API key 与运行时依赖
- 人工复核环节与哈希链审计日志（govdesk audit-verify 校验篡改）
- 换市政仅需替换纯文本数据文件夹，无需改代码

## 适用场景

- 市民查询市政办事要求与费用并获得条文出处
- 引导市民逐步填写办事申请并提交待人工复核
- 市政部门统计无法律依据的问题与表单放弃节点以改进流程

## 场景标签

`RAG` `文档问答` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The intelligent digital front door for municipal public services.
> L43: - **Answers with citations.** Regulations are indexed article by article. Every answer names the article it comes f
> L49: - **Runs offline with zero dependencies.** The default mode quotes articles verbatim and needs no API key. A langua

## 星数曲线

```mermaid
xychart-beta
    title "disi3r/MentorIA_GovDesk 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-27", "2026-12-31"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-12-18 18 → 2026-12-31 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b618767c73a2` · [字段定义](../../DATASET.md)*
