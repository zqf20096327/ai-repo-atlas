# xiaodingfeng/contract-review

⭐ 178 · JavaScript · MIT · 推送 2026-08-05 · [GitHub](https://github.com/xiaodingfeng/contract-review) · [官网](https://contract.fengzhengx.cn) · 个人维护 · 中文 README

**中文合同审查平台：AI 风险分析+知识库问答**

面向中文法律场景的 Web 应用，覆盖合同上传（DOCX/PDF）、自动识别合同类型与主体、风险点输出与法条引用、审查报告导出（HTML/PDF/Word）、OnlyOffice 在线批注与版本对比、法律知识库向量检索（Milvus）、裁判文书增强、智能问答与受控联网搜索。技术栈为 Vue 3 + Node.js/Express + PostgreSQL，通过 Docker Compose 部署 PostgreSQL、Milvus、MinIO、OnlyOffice 等基础设施；需自备 LLM/Embedding/Rerank 的 OpenAI Compatible API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 合同风险审查输出风险点、修改建议、法条引用与谈判博弈模拟
- 知识库向量检索：Embedding/Rerank + Milvus，分通道检索与二次切分
- OnlyOffice 在线协同编辑、条款定位与版本对比
- 视觉模型印章分析（可选）与企查查/天眼查企业核验

## 适用场景

- 上传合同自动生成风险点与修改建议
- 在 OnlyOffice 中在线批注并采纳 AI 建议
- 构建法律知识库并按合同隔离智能问答
- 导入裁判文书增强合同分析

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: > 基于 AI 的中文合同审查与知识库增强平台，支持合同风险分析、OnlyOffice 在线审阅、法律知识检索与智能问答。
> L11: - 📄 合同上传与 AI 预分析
> L48: - 🧠 向量检索与 AI 能力

## 星数曲线

```mermaid
xychart-beta
    title "xiaodingfeng/contract-review 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 169 --> 179
    line [170, 171, 173, 174, 175, 176, 177, 178, 178]
```

2026-12-04 170 → 2027-01-02 178（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `54b4fea0f109` · [字段定义](../../DATASET.md)*
