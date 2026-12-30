# zxfccmm4/magpie-remote

⭐ 176 · Swift · 推送 2026-12-29 · [GitHub](https://github.com/zxfccmm4/magpie-remote) · [官网](https://github.com/zxfccmm4/magpie-remote/releases/latest) · 个人维护

**为 magpie AI 网关打造的 iOS/iPadOS 原生管理控制中心**

面向 yetone/magpie 开源 AI agent 网关与路由中间件的移动端客户端：在 iPhone/iPad 上完成 Provider 与多账号轮换池管理、策略分组与路由决策实时流查看、用量与消费上限、会话转录、Gateway 凭证配额、Skill/MCP 库与插件安全扫描等日常运维。纯 SwiftUI 实现，无 WebView 与第三方依赖，凭据存于系统 Keychain。使用前需自行部署并运行 magpie 服务端，通过地址与 Web Key 连接；v0.7.x 持续同步上游 magpie 的 API 变更。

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

- 管理 70+ 预设 Provider、多账号轮换池与权重、served-model 探测
- 实时路由决策流与历史路由回溯（长轮询）
- 零第三方依赖，凭据存于系统 Keychain，原生 URLSession
- 支持 6 种语言界面与 120Hz ProMotion 长列表

## 适用场景

- 在手机上远程管理自托管 magpie 网关的 Provider 与路由
- 查看 AI 会话转录与 token 用量、消费上限
- 管理 Skill、MCP server 与社区插件的安全扫描

## 场景标签

 · 领域:LLM 基础设施/网关管理客户端

## 证据(README 行号)

> L19: magpie is a powerful, elegant open-source AI agent gateway and routing middleware. Magpie Remote brings its daily o
> L7:  A native Apple control center built for yetone/magpie

## 星数曲线

```mermaid
xychart-beta
    title "zxfccmm4/magpie-remote 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 51 --> 187
    line [62, 65, 78, 130, 137, 141, 144, 147, 149, 150, 152, 151, 153, 154, 162, 165, 169, 168, 170, 172, 176, 176]
```

2026-12-01 62 → 2026-12-30 176（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `231ad918c0f7` · [字段定义](../../DATASET.md)*
