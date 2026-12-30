# mrtinkz/ai-charter

⭐ 47 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mrtinkz/ai-charter) · [官网](https://mrtinkz.github.io/ai-charter/) · 个人维护

**AI 治理章程与模型认证公共登记站的源码**

Universal AI Charter 网站的源码仓库：包含章程全文（按访问公平、治理披露、问责安全等分节）、面向企业的认证文件生成表单（披露公司、版本、训练来源、代理决策、危害类别等字段）、可搜索过滤的认证模型登记册、危害标牌类别与公开的认证 JSON Schema。登记条目以 JSON 文件形式存于仓库，经 PR 审核后上线；当前内置条目为测试样例而非真实公司。技术栈为 React/TypeScript/Vite。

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

- 认证表单生成机器可读的模型披露 JSON 文件
- 可搜索、可过滤的认证模型公共登记册（JSON 数据驱动）
- 公开认证 JSON Schema 与按严重度分色的危害标牌类别
- PR 流程提交认证与新增危害类别

## 适用场景

- 为企业模型生成并提交一份章程认证文件
- 在登记册中搜索已认证模型的披露信息
- 基于公开 Schema 校验或渲染认证 JSON 文件

## 场景标签

 · 领域:AI 治理/伦理与披露

## 证据(README 行号)

> L5: A public site for the Universal AI Charter: a global governance charter built on speeding AI development up,
> L20: - **Registry** (`/registry`) — a searchable, filterable list of certified models, sourced from JSON files under

## 星数曲线

```mermaid
xychart-beta
    title "mrtinkz/ai-charter 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-30"]
    y-axis "stars" 46 --> 49
    line [48, 47, 47]
```

2026-12-01 48 → 2026-12-30 47（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d2ac557b395e` · [字段定义](../../DATASET.md)*
