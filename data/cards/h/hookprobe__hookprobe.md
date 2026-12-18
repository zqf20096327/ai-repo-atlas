# hookprobe/hookprobe

⭐ 56 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 个人维护

**面向家庭/小办公网络的本地优先安全操作系统**

HookProbe OS 是一个本地优先的安全操作系统（pre-release，生产就绪度自评 63%），在单台设备上完成网络观测、威胁检测、证据关联与响应控制。核心机制包括：统一管理 ABI 与唯一配置写入者 cfgd、持有者签名密钥的配置签名与试用/回滚、hsh 管理外壳、Mission Control 网页界面、共享证据模型。本地防护不以云、账号或 AI 服务为前提；AI 仅作为可选规划器与工具型 copilot。当前运行于树莓派 CM5，自研 RK3588 板尚在设计中。家庭网络与高校研究免费，商用需商业许可。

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

- 本地检测与强制执行，不依赖云、账号或 AI 服务
- 签名配置机制：trial 后自动回滚到上一可用配置
- 共享证据模型连接检测、流量、资产与响应
- 统一管理 ABI：hsh 外壳、Web UI 与 AI copilot 共用同一接口

## 适用场景

- 家庭或小办公网络部署本地入侵检测与防护
- 安全运维人员在单一界面完成观测、调查与响应
- 断网环境下独立运行的本地网关防护

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L41: HookProbe OS is designed to put practical security within reach: a local-first security operating
> L91: Inspect and respond at the device, without making cloud connectivity, an account, or an AI service a
> L109: State an outcome instead of hand-editing a pile of device settings. AEGIS is designed to reconcile

## 星数曲线

```mermaid
xychart-beta
    title "hookprobe/hookprobe 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-10", "2026-12-18"]
    y-axis "stars" 53 --> 57
    line [54, 55, 56, 56]
```

2026-11-19 54 → 2026-12-18 56（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5ba340a506c5` · [字段定义](../../DATASET.md)*
