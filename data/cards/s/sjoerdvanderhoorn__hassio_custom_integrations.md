# sjoerdvanderhoorn/hassio_custom_integrations

⭐ 9 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/sjoerdvanderhoorn/hassio_custom_integrations) · 个人维护

**在 Home Assistant 内通过 AI 对话生成与维护自定义集成**

一个 Home Assistant 自定义集成：用户在 HA 内对话描述需求（如新设备支持、网站转传感器），AI agent 负责研究、编写、安装并持续改进集成代码。生成结果出现在 HA 常规集成列表中，可继续对话编辑、共享或卸载；agent 可检查实体状态与集成错误并请求用户批准。运行需要 Home Assistant 2026.11+、管理员账户与 OpenAI Platform API key，默认模型为 gpt-6.1-sol；生成的代码以 HA 权限运行，提示与工具结果可能发送至 OpenAI 并产生费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话式生成、安装并迭代自定义 Home Assistant 集成
- agent 可检查实体状态与集成错误，并在关键操作前请求批准
- 生成的集成进入 HA 常规集成列表，支持继续对话、共享与卸载
- 通过 Marketplace/HACS 安装，也支持手动安装

## 适用场景

- 为没有现成集成的灯具、家电等设备生成集成
- 把网站或市政信息变成 HA 传感器
- 把多个设备、API 或网站的信息合并为一个实体
- 添加包裹追踪、校历等贴合家庭自动化的数据源

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Tell Home Assistant what you need. Custom Integrations uses an AI agent to research, write, install and improve inte
> L21: Click **Add integration**, then **Create custom integration**. The agent prepares code, explains its actions and as
> L37: Requires **Home Assistant 2026.11+**, an administrator account and an **OpenAI Platform API key**. New installation

## 星数曲线

```mermaid
xychart-beta
    title "sjoerdvanderhoorn/hassio_custom_integrations 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2026-12-04 9 → 2026-12-08 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `52e54579d3f2` · [字段定义](../../DATASET.md)*
