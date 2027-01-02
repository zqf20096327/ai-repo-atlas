# privacyfilters/Microsoft-Blocker

⭐ 19 · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/privacyfilters/Microsoft-Blocker) · 个人维护

**拦截微软遥测与追踪流量的 DNS 过滤清单合集**

提供三档拦截强度（Lite/Proper/No Microsoft）的域名过滤清单，用于屏蔽微软遥测、追踪与分析流量，同时按档位保留 Windows Update、Defender、Office/OneDrive、Xbox 等服务的必要连接。提供 Adblock/DNS、Domains、DNSMasq、Hosts 等多种格式，适配 AdGuard Home、Pi-hole、OpenWrt 路由器广告拦截器等全网 DNS 拦截工具，并附各档位白名单清单。README 明确说明越激进的档位破坏的服务越多，且会阻断 Windows 更新等连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三档过滤强度：Lite、Proper、No Microsoft
- 提供 Adblock/DNS、Domains、DNSMasq、Hosts 等多种清单格式
- 每个版本附可手动导入的白名单清单
- 主仓库在 Codeberg，GitHub 为镜像

## 适用场景

- 在家庭网络全网 DNS 拦截器中屏蔽微软遥测
- 保留 Windows 更新功能的同时拦截其余微软连接
- 为 Pi-hole/AdGuard Home 等工具选择合适格式的过滤列表

## 场景标签

 · 领域:网络隐私/过滤清单

## 证据(README 行号)

> L5: Microsoft Blocker is a collection of filters for blocking Microsoft services, telemetry, tracking, analytics, and ot
> L139: |**Adblock / DNS**|AdGuard Home, Adblock-Fast, pfSense + pfBlockerNG, uBlock Origin, Brave Shields, AdGuard for An
> L193: Microsoft Blocker works best with **network-wide firewalls, router adblockers, and DNS sinkholes**. Pick the metho

## 星数曲线

```mermaid
xychart-beta
    title "privacyfilters/Microsoft-Blocker 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 20
    line [14, 15, 18, 19, 19]
```

2026-12-04 14 → 2027-01-02 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9641fea1d956` · [字段定义](../../DATASET.md)*
