# hookprobe/hookprobe

⭐ 55 · Python · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 组织维护

**本地优先的开源安全操作系统：观察网络、检测威胁并统一管理响应**

HookProbe OS 是一个本地优先的安全操作系统（v0.0-26 预发布，AGPL-3.0），在设备本地观察网络、识别可疑活动并将检测关联到共享证据模型，提供 Mission Control 网页界面、内置管理 shell hsh、单一配置写入器 cfgd 与所有者签名配置机制。所有管理客户端经统一 management ABI 访问设备；本地保护不以云、账号或 AI 服务为前提。当前运行在树莓派 CM5 上，仅 QEMU 验证，另有自研 RK3588 安全板卡处于设计阶段（CERN-OHL-S-2.0，硬件部分另有商业许可）。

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

- 本地检测与响应：不依赖云连接、账号或 AI 服务
- 所有者签名的配置机制，含 trial 与自动回滚
- 统一 management ABI：hsh shell、网页 UI、AI copilot 共用同一接口
- 共享证据图关联资产、事件、检测与响应

## 适用场景

- 为家庭或小型办公室网关提供本地入侵检测
- 在没有互联网的离线环境中运行安全防护
- 运维人员在一个界面中追踪检测到响应的全过程
- 在 QEMU 中构建并探索该安全操作系统

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L21: HookProbe OS is designed to put practical security within reach: a local-first security operating
> L90: authorized desired state deterministically; an optional AI planner can help turn intent into an
> L116: |**AEGIS**|Reconciles authorized intent into system state; optional AI assists planning but does not enforce it.|

## 星数曲线

```mermaid
xychart-beta
    title "hookprobe/hookprobe 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-16", "2026-11-27", "2026-12-01"]
    y-axis "stars" 46 --> 56
    line [47, 48, 47, 51, 52, 54, 55, 55]
```

2026-10-29 47 → 2026-12-01 55（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c6d342a6c80a` · [字段定义](../../DATASET.md)*
