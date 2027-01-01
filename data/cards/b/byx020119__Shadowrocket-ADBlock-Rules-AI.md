# byx020119/Shadowrocket-ADBlock-Rules-AI

⭐ 36 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/byx020119/Shadowrocket-ADBlock-Rules-AI) · 个人维护 · 中文 README

**中国大陆环境的 Shadowrocket 分流去广告配置，保障 AI 服务走代理**

面向中国大陆网络环境的 Shadowrocket 分流与去广告规则配置，每日自动构建发布。优先保障 Claude/Claude Code、Meta Muse、Siri 2/3、Telegram 推送专项走代理，同时覆盖抖音、高德、微信等国内 App 直连；内置双层 DoH 分流防海外服务 DNS 泄漏。提供 Standard（6.5 万条广告拦截）与 Lite（644 条精确拦截）两档订阅，可扫码导入或以 RULE-SET 引用单项规则。维护需 Python 3.12+ 本地执行构建与回归测试命令。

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

- 扫码导入 Shadowrocket 订阅，支持自动后台更新
- 五项专项代理规则锁定最高优先级（P0）
- 双层 DoH 分流：国内域名走阿里/腾讯直连，其余走代理防泄漏
- 每日构建锁定上游提交与 SHA-256，发布前自动回归测试

## 适用场景

- 在 Shadowrocket 中一键导入分流去广告配置
- 让 Claude、Siri AI 等海外 AI 服务稳定走代理
- 只引用单项规则保留自己的现有配置
- 国内访问速度与海外服务防泄漏兼顾的分流方案

## 场景标签

 · 领域:网络工具/代理规则配置

## 证据(README 行号)

> L12: 面向中国大陆网络环境的 Shadowrocket 分流与去广告配置
> L16: 优先保障 **Claude / Claude Code、Meta Muse、Siri 2 / Siri 3、Telegram 推送** 稳定走代理，同时完整覆盖抖音、高德、微信等主流国内 App 与 CDN 直连。配置内置国内直连

## 星数曲线

```mermaid
xychart-beta
    title "byx020119/Shadowrocket-ADBlock-Rules-AI 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 24 --> 37
    line [25, 26, 28, 29, 34, 36]
```

2026-12-19 25 → 2027-01-01 36（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b7e11ec93b5f` · [字段定义](../../DATASET.md)*
