# zxfccmm4/magpie-remote

⭐ 186 · Swift · 推送 2027-01-01 · [GitHub](https://github.com/zxfccmm4/magpie-remote) · [官网](https://github.com/zxfccmm4/magpie-remote/releases/latest) · 个人维护

**为 magpie 网关打造的原生 iOS/iPadOS 管理控制中心**

SwiftUI 编写的 yetone/magpie 管理客户端，将 magpie（开源 AI agent 网关与路由中间件）的日常运维带入 iPhone/iPad：管理 Provider 与多账户轮换池、编辑策略分组、查看实时路由决策流与会话记录、管理网关密钥与滑动窗口配额、用量统计与签到。声明与官方 Web 控制台 1:1 对齐，持续同步上游版本新增的 API 字段与功能；零第三方依赖，密钥存于系统 Keychain。需要可访问的 magpie 服务端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 管理 Provider、策略分组、路由与网关密钥的原生 iOS 客户端
- 实时路由决策流（长轮询）与历史路由回溯
- 持续同步上游 magpie 版本的 API 字段（多版本 changelog）
- 纯 SwiftUI、零第三方依赖，密钥存于系统 Keychain

## 适用场景

- 在手机上远程管理自托管 magpie 网关的供应商与路由
- 查看模型用量账单、花费上限与配额签到
- 排查请求命中了哪个供应商的路由决策

## 场景标签

 · 领域:LLM 基础设施/管理客户端

## 证据(README 行号)

> L7:  A native Apple control center built for yetone/magpie
> L19: magpie is a powerful, elegant open-source AI agent gateway and routing middleware. Magpie Remote brings its daily o

## 星数曲线

```mermaid
xychart-beta
    title "zxfccmm4/magpie-remote 星数(近 21 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 125 --> 187
    line [130, 137, 141, 144, 147, 149, 150, 152, 151, 153, 154, 162, 165, 169, 168, 170, 172, 176, 177, 182, 182]
```

2026-12-04 130 → 2027-01-02 182（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5a4e4bb38763` · [字段定义](../../DATASET.md)*
