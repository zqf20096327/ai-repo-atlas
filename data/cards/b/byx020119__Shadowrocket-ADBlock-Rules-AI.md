# byx020119/Shadowrocket-ADBlock-Rules-AI

⭐ 36 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/byx020119/Shadowrocket-ADBlock-Rules-AI) · 个人维护 · 中文 README

**面向中国大陆网络的 Shadowrocket 分流去广告配置，保障海外 AI 服务代理**

为 Shadowrocket 提供的分流与去广告配置，按每日自动构建发布。核心机制：五项专项代理规则（Claude/Claude Code、Meta Muse、两代 Siri、Telegram 推送）锁定最高优先级，国内域名经 felixonmars 与 v2fly 双源核验白名单直连，配合双层 DoH 分流防 DNS 泄漏。提供 Standard（全量拦截，约 6.7 万条）与 Lite（精确拦截，约 4.6 千条）两档配置，以及五个单项配置和纯规则 .list。使用方式为扫码或订阅链接导入；本地复现构建需 Python 3.12+。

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

- 扫码/订阅链接导入，Standard 与 Lite 两档去广告配置
- 五项专项代理规则（含 Claude/Claude Code、Siri AI）置于最高优先级
- 国内白名单经 felixonmars 与 v2fly 双源交叉核验，双层 DoH 分流
- 每日自动构建，发布前运行离线回归测试与异常校验

## 适用场景

- 中国大陆网络环境下让 Claude、Meta Muse 等 AI 服务稳定走代理
- 外版 iPhone 解锁 Apple Intelligence / Siri AI 的网络分流
- 在 Shadowrocket 中按需引入单项 AI 服务规则作为 RULE-SET
- 国内 App 直连与去广告同时兼顾的日常 iPhone 使用

## 场景标签

 · 领域:网络工具/代理规则配置

## 证据(README 行号)

> L12: 面向中国大陆网络环境的 Shadowrocket 分流与去广告配置
> L16: 优先保障 **Claude / Claude Code、Meta Muse、Siri 2 / Siri 3、Telegram 推送** 稳定走代理，同时完整覆盖抖音、高德、微信等主流国内 App 与 CDN 直连。配置内置国内直连

## 星数曲线

```mermaid
xychart-beta
    title "byx020119/Shadowrocket-ADBlock-Rules-AI 星数(近 7 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 37
    line [25, 26, 28, 29, 34, 36, 36]
```

2026-12-19 25 → 2027-01-02 36（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `08963eb0e6ee` · [字段定义](../../DATASET.md)*
