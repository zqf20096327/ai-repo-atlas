# hookprobe/hookprobe

⭐ 55 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 组织维护

**面向家庭/小型网络的本地安全操作系统，提供检测与防护**

HookProbe OS 是一个本地优先的安全操作系统，在设备端观测网络、识别可疑活动、将检测结果关联到证据，并通过统一管理 ABI、单一配置写入组件 cfgd 和所有者签名配置机制进行管理。默认工作区为 SOC（Mission Control web UI），内核自带的 hsh 管理shell 可操作。当前运行于 Raspberry Pi CM5，另在自研 RK3588 板卡设计中；本地防护不以云、账户或 AI 服务为前提，检测与执行分离。当前为 v0.0-26 pre-release，生产就绪度 74%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地包与策略路径在设备端检查流量并执行判定，不依赖浏览器、云或模型响应
- 所有管理客户端经统一 management ABI，cfgd 为唯一配置写入者，配置需所有者签名并以 trial 方式提交/回滚
- 检测、事件、资产与响应汇入共享证据图，Mission Control 提供多个工作区视图
- 支持后续接入云联或自托管控制面进行设备编队管理，本地独立运行不依赖它

## 适用场景

- 为家庭或小型办公室网关提供设备端入侵检测与防护
- 在无云连接、无账户的环境下独立运行安全防护
- 将安全意图声明为期望状态并由系统确定性地落到配置

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L41: HookProbe OS is designed to put practical security within reach: a local-first security operating
> L92: precondition for local protection. Detection is designed to be observable by default; enforcement
> L109: State an outcome instead of hand-editing a pile of device settings. AEGIS is designed to reconcile

## 星数曲线

```mermaid
xychart-beta
    title "hookprobe/hookprobe 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-10", "2026-12-23", "2026-12-27"]
    y-axis "stars" 54 --> 57
    line [55, 56, 55, 55]
```

2026-11-28 55 → 2026-12-27 55（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `20f40cdc5602` · [字段定义](../../DATASET.md)*
