# yangheng95/opencorvus

⭐ 308 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/yangheng95/opencorvus) · [官网](https://opencorvus.com) · 个人维护 · 中文 README

**面向开发者的多小时长程多智能体编排运行时**

OpenCorvus 是一个开源多智能体 harness：用户提供完整任务说明书，由协调的专家小组完成资料调查、实现、对抗性审计、自动修复与交付验证。核心机制包括 122 个签名专家小组、DAG 调度与精炼循环、SQLite 事件账本跨重启恢复、前缀稳定提示以维持 KV 缓存命中率、以及沙箱化执行。运行时为 Bun 1.4，提供桌面工作台（Tauri + SolidJS）、CLI 与 13 个聊天通道，支持自托管，MIT 许可。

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

- 122 个签名专家小组，支持 DAG、精炼循环与条件分支的任务组合
- SQLite 事件账本实现跨重启的持久化与恢复
- 前缀稳定提示构造与分段流式压缩保持长程上下文
- Tauri + SolidJS 桌面工作台与 QuickJS WASM 脚本沙箱

## 适用场景

- 提交一份完整规格说明让多智能体小组自主完成工程实现
- 对生成的代码与结论做独立对抗性审计并自动修复
- 数小时不间断的长程研究或开发任务运行

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Open-source multi-agent harness for multi-hour work: hand OpenCorvus one full specification, and coordinated expert
> L82: 2. Connect any of the `87` supported model providers (local keys or self-hosted endpoints).

## 星数曲线

```mermaid
xychart-beta
    title "yangheng95/opencorvus 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-17"]
    y-axis "stars" 307 --> 309
    line [308, 308]
```

2026-12-14 308 → 2026-12-17 308（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8723bbe2d1de` · [字段定义](../../DATASET.md)*
