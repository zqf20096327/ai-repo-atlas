# JoaquinRuiz/esqueleto-multiagente

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/JoaquinRuiz/esqueleto-multiagente) · [官网](https://www.youtube.com/watch?v=gqRMlwKgyvM) · 个人维护

**人审闭环的多 agent 内容分发 Python 骨架模板**

Python 多 agent 系统骨架：七个 agent 共用单个 SQLite 状态库，其中仅一个用 LLM 起草文案、一个用本地模型生成嵌入，其余五个为普通 Python 流程。核心机制：guardián 规则校验（不调模型）在循环内拦截不合格草稿，所有发布动作由人从队列中批准执行；每步留痕于 rastro 表，中断可续跑，用 SQL 即可查询全部历史。需 Python 3.12 与 uv，测试离线跑通不耗 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七 agent 单 SQLite 状态库，rastro 表防重复执行
- 纯 Python 规则型 guardián 在循环内校验草稿，失败原因回传模型重试（每渠道最多 3 次）
- 人工队列决定发布：批准、编辑、撤销、记录发布 URL
- 提供假 provider（Falso）使测试与演示完全离线运行

## 适用场景

- 搭建个人内容分发流水线，草稿先过规则校验再人工批准发布
- 作为多 agent 系统教学模板，照协议添加自定义 agent、来源与规则
- 在本地用 Ollama 模型跑通起草与嵌入，不产生 API 费用

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Este repositorio es un sistema multiagente en Python reducido a lo esencial: siete agentes que trabajan sobre una so
> L9: La idea que lo sostiene es que los agentes no se hablan entre sí. Cada uno lee del estado lo que le toca, hace su tr
> L31: Mientras no exista `esqueleto.toml`, la configuración sale de `esqueleto.toml.example`, que usa el proveedor falso 

## 星数曲线

```mermaid
xychart-beta
    title "JoaquinRuiz/esqueleto-multiagente 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `68c0592ac360` · [字段定义](../../DATASET.md)*
