# CCOSTAN/Home-AssistantConfig

⭐ 5,337 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/CCOSTAN/Home-AssistantConfig) · [官网](https://www.vcloudinfo.com/) · 个人维护

**公开的家庭 Home Assistant 配置示例库，供浏览借鉴**

作者 Carlo Costanzo 公开其自用智能家居 Home Assistant 的完整 YAML 配置，包含自动化、脚本、场景、仪表盘与所关联的硬件清单（车库门、门锁、漏水检测、喷灌、Powerwall、特斯拉、扫地机等）。README 明确说明这不是开箱即用的部署包，仅作浏览与灵感来源，复用需自行调整实体、密钥与服务；Issues 充当变更日志，GitHub Actions 用于校验公开 YAML。运行在 Docker/compose 上，另附可选的 Codex skills。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供真实家庭环境中的自动化、脚本、场景与仪表盘配置
- 硬件清单与对应配置文件一一对应（约 20 类设备）
- GitHub Actions 校验公开 YAML 与仪表盘
- 附带 Docker add-ons（Duplicati 备份、Cloudflared 隧道、WordPress）

## 适用场景

- 想借鉴他人 Home Assistant 自动化写法的自建智能家居用户
- 为漏水、车库、HVAC、扫地机等设备寻找自动化配置示例
- 参考家庭网络与基础设施监控（WAN、网关、Docker 更新）的配置

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Live, personal Home Assistant configuration shared for **browsing and inspiration**. This is not a turnkey clone-an
> L36: - A live record of how my smart home runs, with real-world automations, scripts, and scenes.
> L31: - Codex skills (optional): Home Assistant Codex Skills

## 星数曲线

```mermaid
xychart-beta
    title "CCOSTAN/Home-AssistantConfig 星数(近 16 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 5309 --> 5339
    line [5316, 5317, 5318, 5320, 5321, 5311, 5327, 5328, 5329, 5331, 5332, 5335, 5334, 5335, 5337, 5337]
```

2026-10-28 5,316 → 2026-11-30 5,337（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `0088dc4b41ce` · [字段定义](../../DATASET.md)*
