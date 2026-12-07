# drobins25/craft

⭐ 74 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：以产品问题驱动功能规划、构建与测试**

一个运行于 Claude Code 的插件，把功能开发组织为规划、构建、测试的流程：通过 /craft:annotate 在浏览器页面上钉注释驱动修改，/craft:mockup 按用途生成三个候选页面供挑选，/craft:dial 在运行中的应用里做 A/B/C/D 对照。核心机制包括 Write Gate——在用户批准前将 Claude 的文件写入/编辑工具置于阻止状态（shell 不受限）、决策记忆、自动归档 bug 的 QA，以及跨会话的 Notebook 项目记忆。面向使用 Claude Code 进行产品开发的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：批准前将 Claude 的 Write/Edit 工具置于 BLOCKED 状态
- 页面注释模式：在打开的标签页上钉注释并实时预览改动
- Notebook 跨会话记录 ideas/todos/notes 并带日期
- QA 自动发现并归档 bug（/craft:analyze qa）

## 适用场景

- 在浏览器中对页面标注并让改动实时落到页面
- 描述页面用途后从三个 mockup 方向中挑选
- 让功能在被批准前代码库保持只读
- 跨会话保留设计决策、待办与项目记忆

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L42: ### Write Gate

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-12-07"]
    y-axis "stars" 68 --> 75
    line [69, 73, 74, 74]
```

2026-11-07 69 → 2026-12-07 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `40cc3cb430ea` · [字段定义](../../DATASET.md)*
