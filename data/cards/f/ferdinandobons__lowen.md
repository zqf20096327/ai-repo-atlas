# ferdinandobons/lowen

⭐ 24 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ferdinandobons/lowen) · [官网](https://ferdinandobons.github.io/lowen/) · 个人维护

**让小内存 Apple Silicon Mac 本地运行大模型的推理引擎**

面向 RAM 有限的 Apple Silicon Mac 的本地 LLM 推理工具：不将模型整体载入内存，而是用 MLX 与自研 Metal 内核把 MoE 专家权重按需从 SSD 流式读取，常用专家保留在 RAM 缓存中，直接在发布的量化权重上计算、不二次量化。提供 Mac 应用（dmg）、CLI 与本地 API 服务器三种使用方式，内置聊天、网页搜索与文件工具。安装模型需约 40 GB 空闲磁盘；README 标注项目为实验性，测试仅覆盖一台 8 GB M2 MacBook Air。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从 SSD 流式读取 MoE 专家权重，8 GB 内存的 M2 Air 上运行 35B 级模型
- 自研 Metal 内核直接计算发布的量化权重，不做二次量化
- 提供 Mac 应用、CLI 与本地 API 服务器三种接口，可接入 OpenCode、Claude Code、Codex CLI 等客户端
- 低缓存下输出与全量读取结果逐位一致（MMLU 1,000 题验证）

## 适用场景

- 在 8–16 GB 内存的老款 Mac 上本地运行大模型
- 为在本机后台运行的编程 agent 提供本地推理后端
- 需要文档不出本机的私有文档问答
- 离线环境下使用聊天与文件工具

## 场景标签

`推理引擎` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  Run large language models on Macs with limited RAM.
> L43: |**Agents and apps**|Start the local API server and connect OpenCode, Claude Code, Codex CLI or another compatible 

## 星数曲线

```mermaid
xychart-beta
    title "ferdinandobons/lowen 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-12-17 21 → 2026-12-24 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b70f4be83c32` · [字段定义](../../DATASET.md)*
