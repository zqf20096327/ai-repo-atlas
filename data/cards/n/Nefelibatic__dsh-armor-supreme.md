# Nefelibatic/dsh-armor-supreme

⭐ 53 · JavaScript · MIT · 推送 2026-12-13 · [GitHub](https://github.com/Nefelibatic/dsh-armor-supreme) · 个人维护 · 中文 README

**DSH agent 的提示词分层装配插件，面向授权红队作业**

一个注册为 DSH agent preset 的插件，将单一静态系统前缀替换为由装配序位、语域锁、帧置换、工具闸门组成的分层上下文管线，含 8 段分序位提示词、轨迹双检查点、23 域 × 8 帧请求换形与工具前后钩子，支持热重载、档位切换（full/lean/off）与网页控制台观测。仅供声明已授权的安全测试、安全研究、教育与 CTF 场景，README 明确禁止未授权使用。需 Node 环境与 DSH 宿主运行。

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

- 8 段分序位提示词注入，插在宿主指导之后，支持幂等挂载与热重载
- 23 域分类 × 8 帧置换，按降级检测升档重发请求
- 轨迹开关双检查点与工具闸门（pre/post-execute 五条钩子）
- HTTP 桥 + 网页控制台 + 应用内面板的可观测控制面

## 适用场景

- 在已授权的渗透测试作业中装配 agent 提示词管线
- 安全研究中对模型的交付形式做分层约束实验
- CTF 竞赛中按域调用内建配方库

## 场景标签

`提示工程` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L5: **分层上下文装配 · Layered Context Assembly for DSH Agents**
> L194: 插件注册为一个 **agent preset**。预设选择器里出现一张卡（`armor-supreme` / 「破甲·至强」），选中才挂八段 + 五条钩子；**未选中的会话零注入**。
> L201: 五条钩子：`agent/pre-step` × 2（重锚、帧轮换）、`system-prompt/assemble`、`tools/pre-execute`、`tools/post-execute`。

## 星数曲线

```mermaid
xychart-beta
    title "Nefelibatic/dsh-armor-supreme 星数(近 15 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 57
    line [6, 10, 13, 15, 17, 19, 20, 23, 27, 29, 31, 35, 36, 45, 53]
```

2026-11-23 6 → 2026-12-15 53（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2a577198fb61` · [字段定义](../../DATASET.md)*
