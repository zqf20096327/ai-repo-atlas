# ModelEngine-Group/unified-cache-management

⭐ 373 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ModelEngine-Group/unified-cache-management) · [官网](https://ucm.readthedocs.io/en/latest/) · 组织维护 · 中文 README

**LLM 推理的统一 KV Cache 管理：复用缓存加速推理**

UCM 定位为推理引擎与存储之间的统一 KV Cache 层，管理缓存的复用、放置与迁移，使兼容的请求和推理实例能复用已有计算，减少重复计算与加速器内存压力。适用于 Agent 工作流、多轮对话、多模态等重复访问相同上下文的场景。引擎适配器、缓存机制、存储后端通过可插拔接口独立演进；全局 KV Store 抽象覆盖文件系统、内存池等后端。功能可用性取决于所选引擎、模型、平台与后端。安装方式与配置示例维护在外部文档中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 推理引擎与存储之间的统一 KV Cache 管理层
- 可插拔引擎适配器、缓存机制与存储后端
- 跨推理进程共享缓存并通过外部存储扩展容量
- 支持 KV Bridge 缓存复用与 PD 迁移

## 适用场景

- 多轮对话场景复用历史上下文的 KV Cache
- Agent 工作流减少重复 prefill 计算
- 通过 SSD/NFS 等外部存储扩展缓存容量

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Unified KV Cache management for LLM inference
> L14: **Unified Cache Manager (UCM) is a unified KV Cache layer between inference engines and storage.** It manages cache

## 星数曲线

```mermaid
xychart-beta
    title "ModelEngine-Group/unified-cache-management 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 361 --> 374
    line [362, 363, 365, 366, 367, 369, 371, 372, 371, 373, 373]
```

2026-12-03 362 → 2027-01-01 373（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `30645adc2001` · [字段定义](../../DATASET.md)*
