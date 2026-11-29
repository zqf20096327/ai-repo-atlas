# nakafaai/nakafa.com

⭐ 81 · TypeScript · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/nakafaai/nakafa.com) · [官网](https://nakafa.com) · 组织维护

**面向 K-12 至大学学生的结构化学习平台（含评估、古兰经学习）**

基于 TanStack Start 与 React 19 的教育平台，覆盖结构化学习、测评、古兰经学习与政治分析，生产站点为 nakafa.com。仓库包含 React 应用、设计系统、Convex 后端、渲染器与集成；教学内容由独立的 Aksara 仓库持有并通过签名发布协议分发。后端包含 native Agent 能力，内容支持英语、印尼语、德语三种 locale。部署目标为 Cloudflare Workers，生产部署仅由 GitHub Actions 在合并到 main 后执行。许可证为 source-available 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化学习、测评、古兰经学习与政治分析多模块平台
- 内容与代码分离：Aksara 仓库持有签名发布的教学内容
- 内置 CAS 数学引擎（Python Durable Object）
- 提供 Convex MCP 与 REST 的 Cloudflare Worker 边缘入口

## 适用场景

- 学生按课程结构进行学习与测评练习
- 教师使用平台进行结构化教学
- 本地搭建开发环境参与平台开发

## 场景标签

 · 领域:教育/在线学习

## 证据(README 行号)

> L5: Nakafa is a source-available educational platform for structured learning,
> L14: contains only live Nakafa product, formatting, and agent contracts. It is not an
> L171: - `packages/backend`: Confect schema, functions, workflows, native Agent capabilities, and integrations

## 星数曲线

```mermaid
xychart-beta
    title "nakafaai/nakafa.com 星数(近 5 点)"
    x-axis ["2026-10-27", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-29"]
    y-axis "stars" 78 --> 82
    line [80, 79, 80, 81, 81]
```

2026-10-27 80 → 2026-11-29 81（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ee3f38716c74` · [字段定义](../../DATASET.md)*
