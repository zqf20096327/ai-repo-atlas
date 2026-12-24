# disi3r/MentorIA_GovDesk

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/disi3r/MentorIA_GovDesk) · 组织维护

**市政服务 AI 助手：引用法规条文解答并代办申请**

开源市政服务助手：法规逐条索引后基于 BM25 检索，回答时注明所引条款，无对应法条时拒绝回答而非编造；引导流程分步收集并校验数据，经公民确认与公务员复核后才提交申请。所有提交进入待人工审核状态，操作写入哈希链审计日志（去除个人数据）并可用 govdesk audit-verify 校验篡改。默认模式逐字引用条文、零依赖离线运行；语言模型为可选，仅用于改写，未引用检索到条款的输出被丢弃。附带虚构市政样本数据与测试集，尚未在真实市政部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐条索引法规、每条回答注明来源条款，无依据即拒绝回答
- 默认模式离线零依赖运行，无需 API key
- 人工复核环节与哈希链审计日志（govdesk audit-verify 检测篡改）
- 适配新市政仅需替换纯文本文件夹，无需改代码

## 适用场景

- 公民咨询市政办事流程与费用时获得带条款引用的答复
- 将本地法规文件整理为文件夹后接入真实市政部署试点
- 用 govdesk stats 分析无依据问题与表单放弃点以改进流程

## 场景标签

`AI 助手` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5:  An open-source assistant that explains municipal procedures by quoting the regulation, and files requests only with
> L26: - **Answers with citations.** Regulations are indexed article by article. Every answer names the article it comes f
> L32: - **Runs offline with zero dependencies.** The default mode quotes articles verbatim and needs no API key. A langua

## 星数曲线

```mermaid
xychart-beta
    title "disi3r/MentorIA_GovDesk 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-18 18 → 2026-12-24 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9a95b257c809` · [字段定义](../../DATASET.md)*
