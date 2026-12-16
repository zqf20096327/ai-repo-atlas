# fhiltscher/awesome-ai-coding-sandboxes

⭐ 37 · Python · CC0-1.0 · 推送 2026-11-23 · [GitHub](https://github.com/fhiltscher/awesome-ai-coding-sandboxes) · [官网](https://fhiltscher.github.io/awesome-ai-coding-sandboxes/) · 个人维护

**为运行 AI 编码代理代码的沙箱做安全分级策展清单**

按安全姿态优先组织的沙箱方案策展清单，收录约 40 个条目，用于隔离运行 AI 编码代理生成的代码。以隔离层级（microVM/gVisor/容器/进程）、出站流量控制强度、凭据处理方式（brokered/env-in）三维构建对比矩阵，每个单元格溯源至项目自身文档，并附结构化数据由 CI 校验。清单另按微虚拟机、容器/gVisor、进程与命名空间三类补充未入矩阵的开源项目，声明不评测冷启动与吞吐。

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

- 按隔离层级、出站控制、凭据处理三维组织的对比矩阵
- 每个矩阵单元格溯源至项目自身文档，缺失处标注 ? 而非猜测
- 矩阵数据由 CI 重新生成并比对，防止结构化数据漂移
- 明确声明仅读文档不做渗透测试，不测量冷启动/吞吐/定价

## 适用场景

- 为 AI 编码代理选择代码执行沙箱方案
- 按出站流量默认拒绝与凭据托管需求筛选候选
- 了解沙箱隔离技术（Firecracker/gVisor/Landlock 等）生态分布

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L1: # Awesome AI Coding Sandboxes Awesome
> L3: > A curated list of sandboxing and isolation solutions for running the code of autonomous **AI coding agents** (Clau
> L18: |Project|Isolation|Egress control|Secrets|Self-host / Managed|State|License|

## 星数曲线

```mermaid
xychart-beta
    title "fhiltscher/awesome-ai-coding-sandboxes 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 27 --> 38
    line [28, 29, 31, 32, 33, 34, 35, 36, 37, 37]
```

2026-11-17 28 → 2026-12-16 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3cb5ed48cae8` · [字段定义](../../DATASET.md)*
