# Ayege/job-hunt-agents

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Ayege/job-hunt-agents) · 个人维护

**为需签证赴外求职者提供多智能体职位搜索与简历生成**

面向需要雇主担保签证或搬迁的求职者的 Python CLI 工具：从企业招聘板、EURES、德国联邦劳工局等官方来源收集职位，先做免费过滤链与链接有效性检查，再调用 LLM 智能体评估签证证据与匹配度，生成 ATS 友好的定制简历与求职信；独立评审面板打分并运行质量循环，仅保留得分提高且无新增虚构内容的修改。编排为纯 Python，模型后端可选 Claude Agent SDK 或任何 OpenAI 兼容端点，经统一运行时强制预算并写审计记录。定位为草稿辅助，用户自行提交申请，无浏览器自动化。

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

- 智能体不绑定供应商：运行于 Claude Agent SDK 或任意 OpenAI 兼容模型，可经 Envoy AI Gateway 路由
- 确定性扫描器、评审者与独立面板三重核查虚构声明，质量循环分数未升则回滚
- 免费过滤链先于模型调用运行，每条命令与智能体设预算上限
- 输出 PDF/Word/JSON Resume 三格式简历及对应求职信，含 ATS 关键词覆盖报告

## 适用场景

- 筛出提供签证担保或搬迁支持的海外职位
- 为每个职位生成定制化 ATS 简历与求职信草稿
- 在可信度受限的招聘文本上防护提示注入并检测编造内容

## 场景标签

`多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A security-first, model-agnostic multi-agent job search for people who need a visa to work abroad.**
> L36: - **Any model, any provider.** Agents are defined without naming a vendor. They run on the Claude
> L82: All orchestration is plain Python. Every agent call goes through one runtime that picks the

## 星数曲线

```mermaid
xychart-beta
    title "Ayege/job-hunt-agents 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-12 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `8981fc521eca` · [字段定义](../../DATASET.md)*
