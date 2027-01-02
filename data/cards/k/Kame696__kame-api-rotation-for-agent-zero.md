# Kame696/kame-api-rotation-for-agent-zero

⭐ 33 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · [官网](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · 个人维护

**为 Agent Zero 提供免费 API key 轮换的插件**

KAME 是运行在 Agent Zero 内部的插件，把多个 API key 与多个模型组成一个池：某个 key 达到限额时切换到下一个，某个模型过载或变慢时并发请求并取最先返回者。它读取错误响应本身而非依赖厂商名称，支持 Reserve 标记的备用模型，提供按模型/按键的用量可视化页面与语音通道复用。通过 Agent Zero Plugin Hub 安装，MIT 许可、无遥测、key 不出现在界面与日志中。本版本以真实 key 在 Google 上完成测试。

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

- key 与模型两级故障切换：限额轮换+慢模型并发竞速
- 读取错误响应本身识别限流，任意带 API key 的 provider 均可用
- Reserve 标记：小模型仅在全部主模型失效时兜底应答
- Agent 内可查询 key 状态，界面与日志不显示完整 key

## 适用场景

- 用多个免费 Gemini key 池化使用，超出单 key 限额时不中断
- 为 Agent Zero 配置多模型 fallback，模型慢或过载时自动切换
- 本地模型作主模型时安排云上 key 作为故障兜底

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: **KAME keeps it going.** Give it several keys and models, and it changes between them by itself. It is free, runs i
> L19: 1. **Install.** In Agent Zero: **Plugins → Plugin Hub**, search **KAME**, install.

## 星数曲线

```mermaid
xychart-beta
    title "Kame696/kame-api-rotation-for-agent-zero 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 27 --> 35
    line [28, 29, 30, 31, 32, 34, 33, 33]
```

2026-12-04 28 → 2027-01-02 33（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1751b1945d11` · [字段定义](../../DATASET.md)*
