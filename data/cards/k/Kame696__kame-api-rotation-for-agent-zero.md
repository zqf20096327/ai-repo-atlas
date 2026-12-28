# Kame696/kame-api-rotation-for-agent-zero

⭐ 34 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · [官网](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · 个人维护

**为 Agent Zero 提供免费 API key 轮换与故障切换的插件**

以 Agent Zero 插件形式安装（Plugin Hub 或拷贝到插件目录），将同一提供商的多个 API key 合成一个池：429 时按 provider 返回的 retryDelay 让被拒 key 休息并切换到健康 key，模型慢或忙时并发请求其他 key/模型，先答者胜。按 provider:model 维护健康状态，60 秒窗口选最空闲 key；提供 API Rotation 页面、聊天命令（/kame 系列）、事件时间线与匿名指纹日志。需要 Agent Zero v1.14+，无需额外依赖与配置。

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

- 多 key 池化轮换：被拒 key 按 provider 指示休息，最长 1 小时
- racing 机制：慢回复同时在其他 key/模型上重发，先答者胜
- 按 provider:model 的身份感知健康管理与 60 秒负载窗口选 key
- 提供 API Rotation 仪表页、/kame 命令集与事件时间线

## 适用场景

- 免费 key（如按项目计配额的 Gemini）频繁撞限时维持可用
- 单一 key 偶发卡死时自动重试
- 多个免费 provider 组合成一个池按优先级回退

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: # 🐢⚡ KAME: free API key rotation for Agent Zero
> L21: 1. **Install.** In Agent Zero: **Plugins → Plugin Hub**, search **KAME**, install. (Or from the GitHub URL `https:/
> L160: |🤝 **Delegated execution**|Agent Zero makes the call; KAME picks the key and binds to A0's model layer by shape, s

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9905b12d0c10` · [字段定义](../../DATASET.md)*
