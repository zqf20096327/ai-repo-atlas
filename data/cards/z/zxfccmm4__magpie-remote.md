# zxfccmm4/magpie-remote

⭐ 172 · Swift · 推送 2026-12-26 · [GitHub](https://github.com/zxfccmm4/magpie-remote) · [官网](https://github.com/zxfccmm4/magpie-remote/releases/latest) · 个人维护 · 中文 README

**为 magpie AI 网关打造的原生 iOS/iPadOS 管理控制中心**

面向 yetone/magpie（开源 AI agent 网关与路由中间件）的移动端控制中心，与官方 Web 控制台对齐。提供 Provider 多账户轮询池管理、路由分组策略编辑、实时路由决策流、Token 用量与支出上限、会话转录、网关密钥配额、敏感信息脱敏、Skills/MCP 服务器管理与插件中心等模块。纯 SwiftUI 实现，零第三方依赖，凭据存于系统 Keychain。需已部署的 magpie 服务器（设 Web Key）方可连接；iOS/iPadOS 26.0+，通过 GitHub Releases 下载 ipa 侧载或从源码构建。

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

- 管理 Provider、路由分组、用量、会话与网关密钥等 magpie 核心模块
- 实时路由决策流（长轮询）与历史路由追溯
- 纯 SwiftUI 实现，零第三方依赖，凭据存系统 Keychain
- 提供 70+ 预设供应商与 served-model 探测

## 适用场景

- 在 iPhone/iPad 上管理自部署 magpie 网关的供应商与路由策略
- 移动端查看 Token 用量、支出上限与请求账本
- 远程管理 Skills、MCP 服务器与社区插件

## 场景标签

 · 领域:LLM 基础设施/网关管理客户端

## 证据(README 行号)

> L19: magpie is a powerful, elegant open-source AI agent gateway and routing middleware. Magpie Remote brings its daily o
> L87: - **GitHub Releases (recommended)** — After a new version is published, GitHub Actions builds `MagpieRemote.ipa`. D

## 星数曲线

```mermaid
xychart-beta
    title "zxfccmm4/magpie-remote 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 44 --> 181
    line [55, 62, 65, 78, 130, 137, 141, 144, 147, 149, 150, 152, 151, 153, 154, 162, 165, 169, 168, 170]
```

2026-11-27 55 → 2026-12-26 170（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f276067a7d5a` · [字段定义](../../DATASET.md)*
