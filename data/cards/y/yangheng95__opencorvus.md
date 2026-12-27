# yangheng95/opencorvus

⭐ 309 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yangheng95/opencorvus) · [官网](https://opencorvus.com) · 个人维护

**多小时长任务的开源多智能体编排运行时与工作台**

开源多智能体 harness：接收一份完整规格说明，由协调的专家小队执行一手资料调研、实现、独立对抗审计、自动自修复与验证交付。运行时基于 Bun 1.4.3，提供 Tauri + SolidJS 桌面工作台与 CLI，用 SQLite 事件账本实现跨重启恢复，前缀稳定的提示构造维持 KV 缓存命中率，分段流式压缩保留原始消息身份。接入 87 个模型供应商，MIT 许可、可自托管。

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

- 122 个签名专家小队，支持 DAG 编排、精炼循环与条件分支
- 独立对抗审计小队发现问题并触发上游自修复
- SQLite 事件账本支持崩溃后恢复会话
- QuickJS WASM 脚本沙箱与 OS 级 workspace-write 权限策略

## 适用场景

- 提交完整规格让多智能体团队连续数小时完成工程实现
- 对智能体产出的代码与数据完整性做独立审计
- 运行量化研究、可玩游戏或自著论文等长时交付任务

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Open-source multi-agent harness for multi-hour work: hand OpenCorvus one full specification, and coordinated expert
> L31: Interactive coding copilots excel at five-minute local edits, and raw agent SDKs require you to build your own pers
> L82: 2. Connect any of the `87` supported model providers (local keys or self-hosted endpoints).

## 星数曲线

```mermaid
xychart-beta
    title "yangheng95/opencorvus 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-26", "2026-12-27"]
    y-axis "stars" 307 --> 310
    line [308, 309, 309]
```

2026-12-14 308 → 2026-12-27 309（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5ae891ca13b3` · [字段定义](../../DATASET.md)*
