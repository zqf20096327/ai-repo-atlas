# hookprobe/hookprobe

⭐ 55 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/hookprobe/hookprobe) · [官网](https://hookprobe.com) · 组织维护

**面向家庭/高校网络的本地优先安全操作系统与入侵防护**

HookProbe OS 是一个本地优先的安全操作系统（当前 v0.0-26 预发布），在树莓派 CM5 上运行，提供网络观测、威胁检测（NAPSE/QSecBit/HYDRA）、证据图谱与统一管理界面。所有管理客户端通过统一管理 ABI 与唯一配置写入器 cfgd 交互，配置采用所有者签名与 trial/回滚机制。本地防护不依赖云、账户或 AI 服务；AEGIS 将授权意图确定性收敛为系统状态，AI 仅辅助规划不执行。许可为源码可得：家庭网络与高校研究免费，商用需商业许可。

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

- 统一管理 ABI + 唯一配置写入器 cfgd，配置需所有者签名并支持 trial/自动回滚
- 本地包检测与阻断，不依赖云或 AI 服务即可防护
- Mission Control 设备端 Web UI，多工作区共享同一证据模型
- 未来硬件规划 RK3588 NPU 与 M.2 AI 加速卡插槽，检测模型可本地运行

## 适用场景

- 为家庭或小型办公室网络提供本地网关级入侵检测与防护
- 高校研究环境中部署并研究网络安全检测
- 以签名配置和可回滚变更方式安全管理网络设备

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L41: HookProbe OS is designed to put practical security within reach: a local-first security operating
> L109: State an outcome instead of hand-editing a pile of device settings. AEGIS is designed to reconcile
> L132: |**Local packet and policy path**|Examines supported traffic and applies an explicit, locally enforceable verdict.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4b946b80e49c` · [字段定义](../../DATASET.md)*
