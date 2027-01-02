# hookprobe/hookprobe

⭐ 55 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 组织维护

**把家用设备变成本地网络安全运行系统的开源系统**

HookProbe OS 是一个本地优先的安全操作系统，运行于 Raspberry Pi CM5 等硬件，将家庭/小型办公网络流量观测、可疑活动检测、证据关联与策略控制整合在设备端完成，不依赖云或账号。管理面通过统一 management ABI 与内核内单一配置写入者 cfgd 走签名配置流程；AEGIS 负责状态调和，AI 仅作为可选规划助手，策略执行由内核负责。当前为 v0.0-26 预发布版本，生产就绪度自报 76%。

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

- 本地检测与策略阻断，无需云、账号或 AI 服务作为前提
- 签名配置 + trial/自动回滚的配置管理（cfgd 单一写入者）
- 自报 76% 生产就绪度，37 项发布门每晚重算
- 检测—证据图谱关联，多工作区共享同一事实模型

## 适用场景

- 给家庭网络部署一台本地安全网关并查看告警证据
- 在断网环境下独立运行入侵检测与策略防护
- 管理从小型网络到多设备节点的安全运维

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L43: HookProbe OS is designed to put practical security within reach: a local-first security operating
> L113: authorized desired state deterministically; an optional AI planner can help turn intent into an
> L135: |**Local packet and policy path**|Examines supported traffic and applies an explicit, locally enforceable verdict.

## 星数曲线

```mermaid
xychart-beta
    title "hookprobe/hookprobe 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-23", "2027-01-02"]
    y-axis "stars" 54 --> 57
    line [55, 56, 55, 55]
```

2026-12-03 55 → 2027-01-02 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7efd54f0cea0` · [字段定义](../../DATASET.md)*
