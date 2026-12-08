# kserve/website

⭐ 113 · MDX · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/kserve/website) · [官网](https://kserve.github.io/website/) · 组织维护

**KServe 模型推理平台的用户文档站点源码仓库**

该仓库存放 KServe 文档网站的源文件，网站基于 Docusaurus 构建，包含版本化文档（0.11 起各版本快照）、博客与社区资源链接。README 说明如何在本地用 Node.js 18+/npm 运行站点（npm install、npm run start），描述目录结构与版本快照维护方式（/versioned_docs/ 冻结快照、/docs/ 仅供 nightly 版），并给出文档贡献规范与问题反馈渠道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Docusaurus 构建的文档网站，支持本地运行（npm install / npm run start）
- 维护自 0.11 起的版本化文档快照，早期版本冻结于归档站点
- 文档版本编辑需分别修改 /versioned_docs/ 各版本副本与 /docs/

## 适用场景

- 查阅 KServe 各发布版本的文档与代码示例
- 为 KServe 文档修复内容或贡献新页面
- 在本地预览文档网站的构建效果

## 场景标签

 · 领域:MLOps/模型推理平台文档

## 证据(README 行号)

> L3: Welcome to the source file repository for our documentation on KServe website.
> L7: The KServe documentation website is built using Docusaurus.

## 星数曲线

```mermaid
xychart-beta
    title "kserve/website 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 112 --> 114
    line [113, 113]
```

2026-11-08 113 → 2026-12-08 113（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c54f5fd4a3d2` · [字段定义](../../DATASET.md)*
