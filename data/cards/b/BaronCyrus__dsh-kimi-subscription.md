# BaronCyrus/dsh-kimi-subscription

⭐ 13 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/BaronCyrus/dsh-kimi-subscription) · 个人维护 · 中文 README

**在 DeepSeek Harness 中接入 Kimi Code 订阅的社区插件**

面向 DeepSeek Harness（DSH）桌面应用的插件，通过订阅 API Key 或设备登录（OAuth 自动刷新）连接 Kimi Code，把模型选择、订阅网页搜索与额度查询集成到 DSH 界面；凭据由 DSH Host 保管，订阅失败不切换到其他付费路由。以插件页填包名安装，也可经 GitHub Releases 下载 .tgz 离线安装或 git clone 本地开发；要求 DSH 0.4.0-rc.1 以上并搭配有效 Kimi Code 订阅，与 DeepSeek、Moonshot AI 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两种连接方式：订阅 API Key 或设备登录，OAuth 支持自动刷新
- 区分国内站 kimi.com 与国际站 kimi.ai，凭据由 DSH Host 管理
- 输入框显示 5h/7d/月度剩余额度，设置页展示用量与加量包余额
- 独立分组选择模型，不覆盖已有 kimi-coding 或 Open Platform 配置

## 适用场景

- 已有 Kimi Code 订阅，想在 DSH 里直接用该订阅写代码、查资料
- 在 DSH 界面查看订阅额度与重置时间
- 订阅与按量计费密钥分开管理，避免凭据混用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: **用 Kimi Code 订阅，在 DSH 里写代码、查资料、看额度。**
> L10: 模型选择、网页搜索和额度查询集成在 DeepSeek Harness，无需另配 Open Platform 按量计费密钥。
> L114: 本项目是社区插件，与 DeepSeek、Moonshot AI 无隶属或背书关系。项目面向本人交互式使用；订阅适用范围请参阅 Kimi Code Community Guidelines。

## 星数曲线

```mermaid
xychart-beta
    title "BaronCyrus/dsh-kimi-subscription 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-25", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 13, 13]
```

2026-12-04 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `bbde6cc13f3c` · [字段定义](../../DATASET.md)*
