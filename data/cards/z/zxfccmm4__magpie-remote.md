# zxfccmm4/magpie-remote

⭐ 169 · Swift · 推送 2026-12-20 · [GitHub](https://github.com/zxfccmm4/magpie-remote) · [官网](https://github.com/zxfccmm4/magpie-remote/releases/latest) · 个人维护 · 中文 README

**为 magpie AI 网关打造的 iOS/iPadOS 原生控制中心**

基于 SwiftUI 的 iOS/iPadOS 客户端，用于管理 yetone/magpie AI agent 网关的日常运维：Provider 多账号轮换、策略分组、路由决策实时流、用量与花费上限、会话记录、Skills/MCP 管理、插件中心与敏感信息脱敏等 11 个功能模块。零第三方依赖，凭证存于系统 Keychain。需先部署 magpie 服务端，通过 Web Key 连接；IPA 通过 GitHub Releases 侧载安装，也可用 Xcode 源码构建。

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

- 11 个功能模块覆盖 Provider、路由、用量、会话、插件等 magpie 运维
- 70+ 预设 Provider、多账号轮换池、served-model 探测
- 零第三方依赖，Web Key 存于系统 Keychain
- 同步上游 magpie v0.1.6760 的 API 能力

## 适用场景

- 在 iPhone/iPad 上管理自托管 magpie 网关的 Provider 与路由策略
- 实时查看请求路由决策流与历史回溯
- 查看 token 用量、花费上限与年度回顾报表
- 移动端管理 Skills、MCP 服务器与社区插件

## 场景标签

 · 领域:LLM 基础设施/网关运维客户端

## 证据(README 行号)

> L19: magpie is a powerful, elegant open-source AI agent gateway and routing middleware. Magpie Remote brings its daily o
> L45: |**⚡ Routing**|Historical routing trace-back; real-time routing decision stream over long polling.|Animated active 

## 星数曲线

```mermaid
xychart-beta
    title "zxfccmm4/magpie-remote 星数(近 20 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 44 --> 180
    line [56, 55, 62, 65, 78, 130, 137, 141, 144, 147, 149, 150, 152, 151, 153, 154, 162, 165, 169, 169]
```

2026-11-24 56 → 2026-12-23 169（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4b5abfcac2ba` · [字段定义](../../DATASET.md)*
