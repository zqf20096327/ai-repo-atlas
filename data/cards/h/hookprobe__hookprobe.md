# hookprobe/hookprobe

⭐ 55 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 组织维护

**为家庭/小型网络提供本地化安全运营的开源安全操作系统**

HookProbe OS 把一台自有设备变为网络的本地安全运营中心：观测流量、识别可疑活动、将告警关联到证据，并按固定规则与用户策略执行阻断，无需云服务或账号。管理通过统一 ABI 与单一配置写入组件 cfgd 完成，配置由所有者密钥签名，支持 trial/自动回滚。当前运行在 Raspberry Pi CM5 上，正在设计基于 RK3588 的自有硬件板（含 NPU 与 M.2 AI 加速器插槽）。当前为 pre-release，生产就绪度自报 76%。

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

- 本地优先：无账号、无云依赖，检测与阻断在设备上完成
- 所有者密钥签名的配置管理，带 trial 与自动回滚机制
- 统一管理 ABI：hsh shell、Mission Control web UI 与 AI copilot 作为客户端接入
- 自建硬件路线图：RK3588 板载 6 TOPS NPU 及可扩展 AI 加速器 M.2 插槽

## 适用场景

- 为家庭网络提供本地入侵检测与防护
- 在小办公环境中集中观测与调查网络安全事件
- 离线环境下独立运行网络安全设备

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  HookProbe OS turns one device you own into a security operations centre for your network.
> L112: State an outcome instead of hand-editing a pile of device settings. AEGIS is designed to reconcile
> L114: explainable plan. The kernel—not an AI model—remains responsible for enforcing authorized policy.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `64ff00c4d6b1` · [字段定义](../../DATASET.md)*
