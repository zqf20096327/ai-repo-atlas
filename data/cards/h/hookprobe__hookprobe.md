# hookprobe/hookprobe

⭐ 55 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 组织维护

**家庭与小型网络使用的本地安全操作系统**

HookProbe OS 是一个 source-available 的安全操作系统，当前运行在 Raspberry Pi CM5 上，提供网络观测、威胁检测、证据关联与本地执行。管理通过统一 management ABI 进行：内核内单一配置写入者 cfgd 负责鉴权、签名校验、trial 与回滚；客户端包括内置 shell hsh、设备自托管的 Mission Control web UI 与 AI copilot 工具。检测与执行本地完成，不依赖云、账号或 AI 服务；检测规则可热重载，配置以所有者签名的 bundle 交付。商业使用需另行许可，当前为 v0.0-26 pre-release，生产就绪度自报 76%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地检测与执行，不要求云连接、账号或 AI 服务
- cfgd 单一配置写入者：签名校验、trial、自动回滚
- 证据图连接资产、事件、检测与响应，多个工作区共享同一状态
- 自报 37 项 release gate 的生产就绪度评分（76%）

## 适用场景

- 给家庭或小型办公室网关提供本地入侵检测与防护
- 在离线环境下运行网络观测与安全检测
- 以统一界面管理一台到多台安全设备

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L41: HookProbe OS is designed to put practical security within reach: a local-first security operating
> L110: authorized desired state deterministically; an optional AI planner can help turn intent into an

## 星数曲线

```mermaid
xychart-beta
    title "hookprobe/hookprobe 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-10", "2026-12-23", "2026-12-31"]
    y-axis "stars" 54 --> 57
    line [55, 56, 55, 55]
```

2026-12-01 55 → 2026-12-31 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b9da0f7a103b` · [字段定义](../../DATASET.md)*
