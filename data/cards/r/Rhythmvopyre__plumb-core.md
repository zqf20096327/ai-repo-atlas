# Rhythmvopyre/plumb-core

⭐ 87 · 推送 2026-12-09 · [GitHub](https://github.com/Rhythmvopyre/plumb-core) · 个人维护 · 中文 README

**面向嵌入式 Linux 工程师的 AI 技能编排框架**

TideLink（仓库 plumb-core）是一个面向嵌入式 Linux 的事件驱动 AI 技能框架：技能可用 C/Lua/Python/shell 编写并编译为 skill.tide 清单，框架按设备状态、资源与温度等事件自动调度、抢占与回滚技能，用 eBPF/cgroup 做资源预算，并提供扫描、技能生成、只读观测、x86 离线仿真等上手路径。面向固件架构师、车载物联网与工业控制器开发者。以静态 Arm64 二进制加 YAML 配置目录分发，要求 Linux 5.15+ 内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 技能以 skill.tide 清单自描述，支持热插拔注册
- 基于 sysfs/netlink/IRQ 事件的事件感知重规划与状态回滚
- eBPF/cgroup 层面强制技能 CPU/内存/IO 预算
- tide-sim 离线仿真器在 x86 上回放 syscall 轨迹做验证

## 适用场景

- 把重复的 I2C 探测、flash 校验脚本封装成可复用技能
- 板卡 bring-up 时自动发现设备节点与内核配置
- 根据温度自适应切换重负载与轻负载技能
- CAN 总线协议自动发现并生成 DBC 建议

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **TideLink** is a modular, event-driven AI skill framework designed for the embedded Linux ecosystem. While the orig
> L41: Skills can be authored in C, Lua, Python (MicroPython for constrained devices), or even pure shell — without any ru
> L105: > No pip, no npm, no curl-based installation rituals. TideLink ships as a single static Arm64 binary + a YAML conf

## 星数曲线

```mermaid
xychart-beta
    title "Rhythmvopyre/plumb-core 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-12-10 87 → 2026-12-11 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `4d57ebff0e49` · [字段定义](../../DATASET.md)*
