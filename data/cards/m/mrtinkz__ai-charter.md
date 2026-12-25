# mrtinkz/ai-charter

⭐ 47 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mrtinkz/ai-charter) · [官网](https://mrtinkz.github.io/ai-charter/) · 个人维护

**通用 AI 治理章程与模型认证公开登记站点**

展示 Universal AI Charter 的静态站点：章程按 Access & Equity、Governance & Disclosure、Accountability & Safety 等分节呈现，主张以可验证披露代替放缓 AI 开发。提供 /certify 表单生成模型认证 JSON 文件（含公司、版本、训练来源、代理决策、危害类别等字段），认证文件经 pull request 汇入 src/data/certifications/ 后进入可搜索筛选的 /registry 列表；另含按严重度着色的危害 placard 分类（可经 PR 扩充）、博客与 FAQ。技术栈为 React/TypeScript/Vite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 认证表单生成含训练来源与危害类别的 JSON 认证文件
- 可搜索、可筛选的认证模型公开登记列表
- 危害 placard 分类按严重度着色，开放 PR 提案扩充
- AI 系统提供机器可读的自我披露机制

## 适用场景

- 为公司模型生成并提交认证文件到公开登记处
- 查询已认证模型的披露信息
- 为新的危害类别提案补充 placard 分类

## 场景标签

 · 领域:AI 治理/知识聚合

## 证据(README 行号)

> L5: A public site for the Universal AI Charter: a global governance charter built on speeding AI development up,
> L16: - **Certify** (`/certify`) — a form for companies to generate a certification file for a model (company, version,
> L20: - **Registry** (`/registry`) — a searchable, filterable list of certified models, sourced from JSON files under

## 星数曲线

```mermaid
xychart-beta
    title "mrtinkz/ai-charter 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 46 --> 49
    line [48, 47, 47]
```

2026-11-26 48 → 2026-12-25 47（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2794919ef46b` · [字段定义](../../DATASET.md)*
