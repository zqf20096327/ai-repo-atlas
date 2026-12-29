# zxfccmm4/magpie-remote

⭐ 176 · Swift · 推送 2026-12-26 · [GitHub](https://github.com/zxfccmm4/magpie-remote) · [官网](https://github.com/zxfccmm4/magpie-remote/releases/latest) · 个人维护 · 中文 README

**为 magpie AI 网关提供的原生 iOS/iPadOS 管理客户端**

Magpie Remote 是为 yetone/magpie（AI agent 网关与路由中间件）打造的原生 iOS/iPadOS 控制端，提供 Provider 与多账号轮换池管理、策略分组与路由决策实时流、用量账单与消费上限、会话记录、Skills/MCP 服务器库与插件中心等模块。纯 SwiftUI 实现，无第三方依赖，密钥存于系统 Keychain。安装途径为 GitHub Releases 侧载（TrollStore/AltStore/SideStore）或 Xcode 源码编译，需 iOS 26.0+。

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

- 管理 Provider、策略分组、路由决策实时流与用量账本
- 70+ 预设 Provider、多账号轮换池与权重配置
- 纯 SwiftUI、零第三方依赖，密钥存于系统 Keychain
- IPA 经 GitHub Actions 自动构建，支持 AltStore/SideStore 源更新

## 适用场景

- 在 iPhone/iPad 上远程管理自托管 magpie 网关
- 随时查看 token 用量、消费上限与签到额度
- 在移动端管理路由分组、Provider 轮换池与会话记录

## 场景标签

 · 领域:LLM 基础设施/网关管理客户端

## 证据(README 行号)

> L7:  A native Apple control center built for yetone/magpie
> L19: magpie is a powerful, elegant open-source AI agent gateway and routing middleware. Magpie Remote brings its daily o
> L62: |**🏢 Providers**|70+ preset vendors; multi-account rotation pools and weights; served-model probes; retry/no-queue/
> L66: |**⚡ Routing**|Historical routing trace-back; real-time routing decision stream over long polling.|Animated active 

## 星数曲线

```mermaid
xychart-beta
    title "zxfccmm4/magpie-remote 星数(近 22 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 51 --> 187
    line [62, 65, 78, 130, 137, 141, 144, 147, 149, 150, 152, 151, 153, 154, 162, 165, 169, 168, 170, 172, 176, 176]
```

2026-11-30 62 → 2026-12-29 176（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `29e8254ad000` · [字段定义](../../DATASET.md)*
