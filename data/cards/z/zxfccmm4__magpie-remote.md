# zxfccmm4/magpie-remote

⭐ 168 · Swift · 推送 2026-12-23 · [GitHub](https://github.com/zxfccmm4/magpie-remote) · [官网](https://github.com/zxfccmm4/magpie-remote/releases/latest) · 个人维护 · 中文 README

**为 magpie AI 网关打造的 iOS/iPadOS 原生管理客户端**

面向 yetone/magpie（AI agent 网关与路由中间件）的移动端控制中心，将日常运维搬到 iPhone/iPad：管理 Provider 与多账号轮换池、策略分组与路由决策流、用量统计与消费上限、会话记录、网关凭证与配额，以及 Skills/MCP 服务器与插件管理。纯 SwiftUI 实现、零第三方依赖，密钥存于系统 Keychain；需已部署 magpie 服务器，通过 Web Key 连接实例。提供 GitHub Releases 下载 IPA 或用 Xcode 从源码构建。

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

- 管理 70+ 预设 Provider、多账号轮换池与策略分组
- 实时路由决策流与历史路由回溯
- 用量统计、消费上限与配额签到
- Skills/MCP 服务器与插件的安全扫描与管理

## 适用场景

- 在手机上远程管理自托管的 magpie AI 网关
- 查看各 Provider 路由命中与 token 用量
- 管理 Claude Code 等 agent 的模型配置与配额

## 场景标签

 · 领域:LLM 基础设施/网关管理客户端

## 证据(README 行号)

> L19: magpie is a powerful, elegant open-source AI agent gateway and routing middleware. Magpie Remote brings its daily o
> L55: |**⚡ Routing**|Historical routing trace-back; real-time routing decision stream over long polling.|Animated active 

## 星数曲线

```mermaid
xychart-beta
    title "zxfccmm4/magpie-remote 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 44 --> 180
    line [55, 62, 65, 78, 130, 137, 141, 144, 147, 149, 150, 152, 151, 153, 154, 162, 165, 169, 168, 168]
```

2026-11-26 55 → 2026-12-25 168（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `28c1d159c36c` · [字段定义](../../DATASET.md)*
