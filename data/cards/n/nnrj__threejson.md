# nnrj/threejson

⭐ 40 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/nnrj/threejson) · [官网](https://threejson.org/) · 个人维护 · 中文 README

**给开发者的 JSON 声明式 Three.js 3D 场景运行时**

以 JSON 配置驱动 Three.js 场景构建的运行时库，替代手写大量 Three.js 样板代码；设计目标为持久、可变、可扩展的 3D 世界，既支持人工编写场景 JSON，也支持 AI 与 Agent 生成和控制场景（通过仓库内的 agent bridges、MCP 工具）。提供运行时/核心/聚合等多个入口、可选能力包（归档、GIF、CSG、SDF 文本）、JSON patch 更新接口及静态资源 CDN 回退机制。附中文编辑器 SceneStudio（alpha）。Node.js 24+ 用于测试与工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSON 配置驱动 Three.js 场景，多入口运行时（runtime/core/聚合）
- 设计面向 AI 与 Agent 驱动的场景生成与控制（agent bridges、MCP）
- JSON patch 接口支持场景的可变更新
- 静态资源本地优先、CDN（jsDelivr）回退

## 适用场景

- 用 JSON 配置而非手写代码搭建 Three.js 场景
- 让 AI/Agent 生成和修改持久化 3D 世界
- 制作可导出离线 HTML 的交互式教学场景

## 场景标签

`代码生成` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: ThreeJSON is a JSON-driven declarative scene runtime for Three.js, designed for persistent, mutable and extensible 
> L70: > **Agent as Operator** — Agents are operators.
> L141: Clone the repo and serve it over HTTP (e.g. Live Server). For ordinary JSON scenes, map **`threejson/runtime`** → 

## 星数曲线

```mermaid
xychart-beta
    title "nnrj/threejson 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-31"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-12-02 39 → 2026-12-31 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c1c47b1e02ce` · [字段定义](../../DATASET.md)*
