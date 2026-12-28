# Kame696/kame-api-rotation-for-agent-zero

⭐ 34 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · [官网](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · 个人维护

**Agent Zero 插件：多 API 密钥与模型自动轮换**

作为 Agent Zero 的插件运行，将用户提供的多个 API key 与模型组成池：命中限额或模型过载时自动切换到下一个 key/模型，回复过慢时并发请求先答者胜。通过读取错误而非识别厂商名来判断切换，提供中央菜单的轮换状态页（每个模型一环、每把 key 一片）与密钥脱敏显示。MIT 许可、无自有服务器与遥测，仅使用用户自己列出的模型，本版本经真实 key 测试的厂商为 Google。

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

- key 限额时按厂商要求休眠并自动切换下一把
- 模型过慢时并发询问，先答者胜的竞速机制
- API Rotation 页面按模型/密钥可视化轮换状态，密钥全程脱敏
- Agent 可对话查询当前 key 与模型的可用情况

## 适用场景

- 用多把免费 key 跑 Agent Zero，遇到限额自动切换
- 单一 key 偶发卡顿或超时时需要重试与回退
- 同时使用多个模型或厂商并自动故障转移

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: **KAME keeps it going.** Give it several keys and models, and it changes between them by itself. It is free, runs i
> L19: 1. **Install.** In Agent Zero: **Plugins → Plugin Hub**, search **KAME**, install.

## 星数曲线

```mermaid
xychart-beta
    title "Kame696/kame-api-rotation-for-agent-zero 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-27", "2026-12-28"]
    y-axis "stars" 25 --> 35
    line [26, 27, 28, 29, 30, 31, 32, 34]
```

2026-11-29 26 → 2026-12-28 34（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0877e5e2900a` · [字段定义](../../DATASET.md)*
