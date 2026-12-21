# BaronCyrus/dsh-packycode-api

⭐ 31 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/BaronCyrus/dsh-packycode-api) · 个人维护 · 中文 README

**DSH 插件：用 PackyCode Key 做模型路由、Key 轮换与余额展示**

面向 DeepSeek Harness（DSH）的插件：安装后自带 PackyCode 模型分组，无需配置 provider；支持多个 API Key 按添加顺序使用，额度用尽或被拒时自动切换下一个，并按分组匹配模型通道；设置页展示每个 Key 的剩余/已用/额度与重置周期。Claude 的 cc 分组走本机 Claude Code CLI，其余分组走插件内 HTTP；另提供网页搜索路由、图片生成 Key、Codex/Antigravity CLI 安装检测。凭据仅存于 DSH 凭据文件，不读环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 安装后模型选择器出现 PackyCode 分组，不需改 YAML 或配 provider
- 多 Key 按顺序轮换，额度用尽或 401 时自动切换并停用
- 余额展示：每 Key 的剩余、已用、额度、重置周期与用量条
- cc 分组 Claude 会话由本机 Claude Code CLI 执行，DSH 负责授权与展示

## 适用场景

- 在 DSH 中通过 PackyCode Key 使用多个模型而无需改配置
- 管理多个 Key 的额度并自动轮换避免中断
- 查看各 Key 余额与分组可用的模型覆盖情况

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **用 PackyCode 的 API Key，在 DSH 里选模型、轮换 Key、看余额。**
> L23: |**自带模型路由**|安装后模型选择器出现 `PackyCode` 分组，不需要配置 provider，也不用改 `cordis.patch.yml`|
> L25: |**多 Key 按顺序使用**|额度用尽或 Key 被拒绝时自动切到下一个可用 Key；失败的那一步由重试接手|

## 星数曲线

```mermaid
xychart-beta
    title "BaronCyrus/dsh-packycode-api 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-22 25 → 2026-12-21 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `67e233d62cda` · [字段定义](../../DATASET.md)*
