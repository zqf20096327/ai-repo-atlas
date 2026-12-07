# huggingface/Mongoku

⭐ 1,426 · Svelte · MIT · 推送 2026-12-06 · [GitHub](https://github.com/huggingface/Mongoku) · 组织维护

**团队自托管的 MongoDB 网页图形客户端**

基于 TypeScript/Node.js/SvelteKit 构建的 MongoDB 网页客户端，可在浏览器中直接查询数据，支持本地或远程部署供团队共用。提供 npm 全局安装与 Docker 镜像两种部署方式，通过环境变量配置默认连接主机与反向代理子路径。针对旧版 MongoDB（<4.2）与 AWS DocumentDB（<5.0）提供 compat 标签的旧驱动版本。README 未提及 AI 相关功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器中直接查询 MongoDB 数据，支持本地或任意主机自托管
- npm 全局安装与 Docker 镜像两种部署方式
- 为旧版 MongoDB/DocumentDB 提供 compat 旧驱动版本
- 支持文档间映射导航

## 适用场景

- 给团队部署一个网页版 MongoDB 数据查看与查询工具
- 在本地快速浏览和查询自己的 MongoDB 数据库
- 连接旧版 MongoDB 或 AWS DocumentDB 时使用 compat 版本

## 场景标签

 · 领域:数据库/开发工具

## 证据(README 行号)

> L5: MongoDB client for the web. Query your data directly from your browser. You can host it locally,
> L9: operations, including sort/skip/limit. Built on TypeScript/Node.js/SvelteKit.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/Mongoku 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-20", "2026-11-29", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1425 --> 1430
    line [1427, 1428, 1429, 1428, 1427, 1426, 1426]
```

2026-11-07 1,427 → 2026-12-07 1,426（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `af4b67e2d71d` · [字段定义](../../DATASET.md)*
