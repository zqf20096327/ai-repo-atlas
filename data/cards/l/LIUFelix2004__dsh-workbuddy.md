# LIUFelix2004/dsh-workbuddy

⭐ 285 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/LIUFelix2004/dsh-workbuddy) · 个人维护 · 中文 README

**把 WorkBuddy 账号接入 DeepSeek Harness 的插件**

DeepSeek Harness 的插件，将多个 WorkBuddy 账号汇成一个 provider：本地端口上运行账号池，按轮询转发请求，失败/限流账号进入冷却并换号重试；模型目录从本机 WorkBuddy 产品配置读取，每账号显示积分余额。内置 fetch 守卫改写 system 文本与 User-Agent 以规避网关 11128 校验，并可与 dsh-purge 配合叠加人格覆盖层。要求 DeepSeek Harness ≥0.2.1 与 Node.js ≥18；目标用户为 WorkBuddy 国内版账号持有者。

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

- 多账号池：轮询转发、401/429/5xx 分级冷却与自动换号重试
- 模型目录读本机 WorkBuddy 配置，与客户端一致并支持账号间合并
- 自动修正触发网关 11128 拦截的 system 文本与 User-Agent
- 面板逐账号显示积分余额、套餐明细与冷却状态

## 适用场景

- 在 DeepSeek Harness 里用多个 WorkBuddy 账号轮流调用模型
- 不想开着 WorkBuddy 桌面端，直接以裸模型方式调用
- 想在面板里查看各账号剩余积分并自动换号

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 把 **WorkBuddy 账号**接进 **DeepSeek Harness**：**所有账号共用一家提供商**（`WorkBuddy`），模型是池内并集，请求按账号轮流转发；每个账号的积分余额单独显示，并自动绕过网关的 11
> L36: 要求：DeepSeek Harness `0.2.1` 或更高（web / desktop 均可），Node.js `>= 18`。

## 星数曲线

```mermaid
xychart-beta
    title "LIUFelix2004/dsh-workbuddy 星数(近 20 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-19", "2026-12-21"]
    y-axis "stars" 45 --> 306
    line [66, 135, 152, 167, 176, 214, 239, 246, 249, 257, 258, 262, 264, 265, 270, 281, 283, 284, 285, 285]
```

2026-11-22 66 → 2026-12-21 285（+219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `0bc51fc50981` · [字段定义](../../DATASET.md)*
