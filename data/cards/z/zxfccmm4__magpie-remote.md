# zxfccmm4/magpie-remote

⭐ 182 · Swift · 推送 2026-12-30 · [GitHub](https://github.com/zxfccmm4/magpie-remote) · [官网](https://github.com/zxfccmm4/magpie-remote/releases/latest) · 个人维护 · 中文 README

**为 magpie 网关打造的原生 iOS/iPadOS 管理控制中心**

基于 SwiftUI 的原生 iOS/iPadOS 应用，用于远程管理 yetone/magpie AI 网关与路由中间件的日常运维：Provider 多账号轮换与权重、策略分组与路由决策实时流、令牌用量与消费上限、会话转录、Gateway 密钥配额、Skills/MCP 库与插件中心。零第三方依赖，凭据存系统 Keychain，需部署并运行 magpie 服务端后使用，支持 6 种界面语言。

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
- 用量账本、消费上限卡与签到功能
- Skills/MCP 库与插件中心，含安全扫描

## 适用场景

- 在 iPhone/iPad 上远程管理自托管 magpie 网关
- 查看 AI 请求的路由走向与令牌用量
- 管理 Claude Code/Codex/Gemini 等 agent 的默认模型

## 场景标签

 · 领域:LLM 基础设施/网关管理客户端

## 证据(README 行号)

> L19: magpie is a powerful, elegant open-source AI agent gateway and routing middleware. Magpie Remote brings its daily o
> L91: |**🏢 Providers**|70+ preset vendors; multi-account rotation pools and weights; served-model probes; retry/no-queue/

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ae6def4be90a` · [字段定义](../../DATASET.md)*
