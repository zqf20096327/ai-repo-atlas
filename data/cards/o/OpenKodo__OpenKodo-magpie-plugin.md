# OpenKodo/OpenKodo-magpie-plugin

⭐ 5 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/OpenKodo/OpenKodo-magpie-plugin) · [官网](https://openkodo.dev) · 个人维护

**在 Magpie/OpenCode 中接入 OpenKodo 模型的 provider 插件**

面向 Magpie 与 OpenCode 的 provider 插件，provider id 为 openkodo。将 OpenKodo 的套餐、积分、用量窗口与实时模型目录展示到客户端界面：显示三档滚动消费窗口（5 小时、7 天、月度）、每模型 5 小时请求护栏、模型思考等级及 /api/public/models 实时目录。插件通过 OpenKodo API key 验证用量接口，仅存储 key，不创建 key、变更套餐或消费积分。模型列表通过 /v1 接口实时获取，含离线启动的内置回退目录。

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

- 展示 5 小时/7 天/月度三档滚动积分用量窗口与重置时间
- 显示每模型 5 小时请求护栏与 thinking 等级（来自 /v1/models 描述符）
- 模型目录实时获取并带离线回退
- 仅存储 API key，不执行写操作（不建 key/改套餐/花积分）

## 适用场景

- 在 Magpie/OpenCode 中接入 OpenKodo 模型服务
- 监控套餐积分的滚动窗口用量与剩余请求数估算
- 根据用量提示决定压缩对话或切换更轻量模型

## 场景标签

 · 领域:LLM 基础设施/模型接入

## 证据(README 行号)

> L3: Provider plugin that puts OpenKodo into Magpie and
> L54: - Base URL: `https://api.openkodo.dev/v1`
> L55: - SDK: `@ai-sdk/openai-compatible`

## 星数曲线

```mermaid
xychart-beta
    title "OpenKodo/OpenKodo-magpie-plugin 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2026-12-21 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `95dd8bd29a86` · [字段定义](../../DATASET.md)*
