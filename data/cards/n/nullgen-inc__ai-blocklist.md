# nullgen-inc/ai-blocklist

⭐ 14 · JavaScript · CC0-1.0 · 推送 2026-10-15 · [GitHub](https://github.com/nullgen-inc/ai-blocklist) · [官网](https://nullgen.ai) · 组织维护

**给家长/管理员屏蔽生成式 AI 站点与 API 的每日更新封锁清单**

由 Nullgen 维护的生成式 AI 封锁清单，收录 103 个厂商共 211 个主机名，覆盖 ChatGPT、Claude、Gemini 等。清单每日由 GitHub Action 从厂商目录自动生成，提供 hosts、AdGuard、裸域名与 JSON 四种格式，供 Pi-hole、AdGuard Home、uBlock Origin、NextDNS 等订阅。收录规则为：仅当 apex 域整体专用于 AI 时才封锁整个域，共享域（google.com 等）只列产品子域；嵌入在大产品中的 AI 功能不在封锁范围。许可为 CC0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC0-1.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 103 个厂商、211 个主机名，每日自动更新
- 四种格式：hosts / AdGuard / 域名 / vendors.json
- apex 专用域整域封锁、共享域仅列子域的收录规则
- CC0 公共领域许可，可自由分叉与合并

## 适用场景

- 在家庭 Pi-hole/AdGuard 上拦截孩子访问生成式 AI 网站
- 学校或企业网络统一屏蔽 AI 聊天与作图站点
- 按厂商单独订阅某一款产品的封锁文件

## 场景标签

 · 领域:网络安全/家长控制

## 证据(README 行号)

> L1: # AI Blocklist
> L3: A maintained blocklist of known generative-AI websites, apps, and API hosts —
> L61: This list blocks **known** AI websites, apps, and their API hosts. The list

## 星数曲线

```mermaid
xychart-beta
    title "nullgen-inc/ai-blocklist 星数(近 10 点)"
    x-axis ["2026-10-28", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-18", "2026-12-20"]
    y-axis "stars" 2 --> 15
    line [3, 4, 3, 5, 6, 11, 12, 13, 14, 14]
```

2026-10-28 3 → 2026-12-20 14（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a38903819447` · [字段定义](../../DATASET.md)*
