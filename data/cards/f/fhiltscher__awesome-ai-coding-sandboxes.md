# fhiltscher/awesome-ai-coding-sandboxes

⭐ 38 · Python · CC0-1.0 · 推送 2026-12-17 · [GitHub](https://github.com/fhiltscher/awesome-ai-coding-sandboxes) · [官网](https://fhiltscher.github.io/awesome-ai-coding-sandboxes/) · 个人维护

**面向运行 AI 编码代理代码的沙箱安全清单**

按安全态势优先组织的沙箱方案清单：为运行自主 AI 编码代理（Claude Code、Codex、OpenHands 等）生成的代码提供隔离方案编目，覆盖 50 余个项目，按隔离层级（microVM/gVisor/容器/进程）、出站网络控制强度与密钥处理方式（brokered/env-in）构建对比矩阵，并区分自托管与托管部署、状态持久性与许可证。数据来源标注为各项目自身文档，未文档化的字段标 `?`，并说明该排名不测量冷启动、吞吐与定价。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 沙箱项目的隔离/出站/密钥三维权对比矩阵
- 按隔离层级与出站控制强度的安全态势排序
- 标注 EU 数据驻留、控制面可达性等部署事实
- 矩阵数据由 CI 生成并 diff 校验结构化 JSON

## 适用场景

- 为 AI 编码代理选沙箱时按隔离与出站控制筛选候选
- 评估自托管沙箱方案的许可证与部署方式
- 了解 deny-default 出站与 brokered 密钥的项目分布

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # Awesome AI Coding Sandboxes Awesome
> L3: > A curated list of sandboxing and isolation solutions for running the code of autonomous **AI coding agents** (Clau

## 星数曲线

```mermaid
xychart-beta
    title "fhiltscher/awesome-ai-coding-sandboxes 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 39
    line [31, 32, 33, 34, 35, 36, 37, 38, 38]
```

2026-11-20 31 → 2026-12-19 38（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8523b8112d8a` · [字段定义](../../DATASET.md)*
