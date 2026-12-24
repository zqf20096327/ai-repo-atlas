# koven2049/abacat

⭐ 3 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/koven2049/abacat) · [官网](https://abacat.koven2049.app) · 个人维护 · 中文 README

**本地统计 AI 编码工具 token 用量与成本的仪表盘**

Abacat 从 Codex、Claude Code 等 AI 编码工具本地采集使用记录，聚合到单一仪表盘：按项目与会话比较 token 分布，展示缓存命中率与按 API 价格估算的成本，细分 MCP 服务器、skills 与内置工具的调用情况。数据保留在本机，无需账户，自托管仪表盘默认不采集遥测；支持多设备配对同步、手机扫码查看与 iOS 桌面小组件。安装方式为下载 ZIP 或 git clone，运行需 Node.js 22.15+/24。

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

- 从 Codex、Claude Code 等工具本地采集用量，启动时及每 15 分钟采集一次
- 多设备配对同步，手机扫码查看，iOS Scriptable 小组件
- MCP 服务器/skills/内置工具的调用细分与重试诊断
- 无账户、默认无遥测的本地优先设计

## 适用场景

- 查看各项目、会话的 token 消耗与成本估算
- 分析 MCP 工具的返回数据量与重试情况
- 在多台电脑间汇总用量并在手机上查看

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L12: Abacat tracks usage locally from Codex, Claude Code, and other AI coding tools, with one dashboard for all your com
> L65: Abacat collects usage at startup and every 15 minutes afterward. You can close the terminal. After a restart, run t

## 星数曲线

```mermaid
xychart-beta
    title "koven2049/abacat 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `5dc9c4cb0c43` · [字段定义](../../DATASET.md)*
