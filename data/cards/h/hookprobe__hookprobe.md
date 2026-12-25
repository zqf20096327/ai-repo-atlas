# hookprobe/hookprobe

⭐ 55 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 个人维护

**面向家庭/小型网络的本地优先安全操作系统**

HookProbe OS 是一个本地优先的网络安全操作系统，运行在 Raspberry Pi CM5 上：通过 heqk 内核观测网络流量，经 NAPSE 等组件做威胁检测，将信号汇入统一证据模型，并通过 Mission Control 网页界面与 hsh 管理 shell 提供运营工作区。配置采用所有者签名与试运行自动回滚机制；检测与执行在设备本地完成，不强制依赖云端、账号或 AI 服务。当前为 v0.0-26 预发布，生产就绪度自评 72%，AI 规划器为可选项且不负责策略执行。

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
- 所有者签名配置，试运行失败自动回滚到上次有效设置
- 单一管理 ABI 与唯一配置写入者 cfgd，支持 hsh/Web UI/工具三类客户端
- 证据图谱连接资产、事件、检测与响应，多工作区共享同一事实

## 适用场景

- 为家庭或小型办公室网关提供入侵检测与防护
- 运营者在一个界面内完成观测、检测、调查与响应
- 离线或断网环境下独立运行本地安全防护

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L93: Inspect and respond at the device, without making cloud connectivity, an account, or an AI service a
> L111: State an outcome instead of hand-editing a pile of device settings. AEGIS is designed to reconcile
> L138: |**AEGIS**|Reconciles authorized intent into system state; optional AI assists planning but does not enforce it.|

## 星数曲线

```mermaid
xychart-beta
    title "hookprobe/hookprobe 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 55, 55]
```

2026-11-26 54 → 2026-12-25 55（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d8b2cdec93aa` · [字段定义](../../DATASET.md)*
