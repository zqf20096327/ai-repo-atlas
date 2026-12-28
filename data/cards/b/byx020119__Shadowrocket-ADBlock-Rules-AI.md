# byx020119/Shadowrocket-ADBlock-Rules-AI

⭐ 29 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/byx020119/Shadowrocket-ADBlock-Rules-AI) · 个人维护 · 中文 README

**面向中国大陆的 Shadowrocket 分流去广告规则，专项代理外版 AI 服务**

为 Shadowrocket 提供每日自动构建的分流与去广告配置，V2 分 Standard 与 Lite 两档，共用专项代理、国内白名单与双层 DoH。五项专项规则覆盖 Claude/Claude Code、Meta Muse、二代/三代 Siri（Apple Intelligence）与 Telegram 推送，置为最高优先级；国内域名由 felixonmars 与 v2fly 双源交叉核验后走阿里/腾讯 DoH 直连。用户扫码或订阅链接导入，另提供单项 .conf/.list 规则，构建流程需 Python 3.12+ 在本地复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Standard 含 64,915 条规则（广告拦截 60,961 条），Lite 仅 636 条精确广告主机
- 五项专项规则（Claude/Muse/Siri/Telegram）锁定最高优先级 P0
- 双层 DoH 分流：国内域名走阿里/腾讯 DoH，其余经代理走 Cloudflare/Google DoH 防泄漏
- 锁定上游提交与 SHA-256 从头编译，发布前自动跑离线回归测试

## 适用场景

- 在中国大陆网络环境稳定访问 Claude、Meta Muse 等海外 AI 服务
- 外版 iPhone 解锁 Siri AI / Apple Intelligence 走代理
- iPhone 上同时获得广告拦截与国内外分流加速
- 只想单独引入某项专项规则到现有 Shadowrocket 配置

## 场景标签

 · 领域:网络代理/规则配置

## 证据(README 行号)

> L12: 面向中国大陆网络环境的 Shadowrocket 分流与去广告配置
> L16: 优先保障 **Claude / Claude Code、Meta Muse、Siri 2 / Siri 3、Telegram 推送** 稳定走代理，同时完整覆盖抖音、高德、微信等主流国内 App 与 CDN 直连。配置内置国内直连
> L20: 直接用 iPhone 相机扫码，在 Shadowrocket 中确认下载并启用即可（也可以复制订阅链接，到「配置 → 右上角 ＋」粘贴导入，首页「全局路由」选「配置」）。日常主力推荐 **Standard**，追求极简低误杀选 *

## 星数曲线

```mermaid
xychart-beta
    title "byx020119/Shadowrocket-ADBlock-Rules-AI 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 24 --> 30
    line [25, 26, 28, 29, 29]
```

2026-12-19 25 → 2026-12-28 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `75997b3cc16c` · [字段定义](../../DATASET.md)*
