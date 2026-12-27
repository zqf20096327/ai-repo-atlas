# danieljustus/symaira-eraseme

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/danieljustus/symaira-eraseme) · [官网](https://symaira.com) · 个人维护

**向数据经纪商行使 GDPR/CCPA 删除权的本地 CLI 与 macOS 应用**

本地优先的 Rust CLI，配套 SwiftUI 原生 macOS 应用与带认证的 MCP JSON-RPC 接口，用于向数据经纪商发送删除请求并跟踪流程。内置 1,200+ 经纪商注册表（含辖区与法律元数据），事件溯源 SQLite 存储、期限处理、收件箱分拣、报告与人工兜底任务；通过共享 Rust LLM provider 层做回信分类与反驳信生成。 Beta 状态，部分经纪商网页流程仍需人工复核，仅支持 macOS arm64 与 Linux（amd64/arm64）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 1,200+ 数据经纪商注册表，含辖区与法律元数据
- 本地 MCP HTTP JSON-RPC 服务器，35 个目录化工具与 Bearer 认证
- AES-256-GCM 身份加密与 Fernet 数据库静态加密、显式破坏性操作同意
- 可选泄露监测（XposedOrNot/HIBP）与离线数字足迹评分

## 适用场景

- 批量向数据经纪商提交并跟踪 GDPR/CCPA 删除请求
- 监控邮箱是否出现在泄露数据库中
- 梳理个人数字足迹并生成行动方案

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: Symaira EraseMe helps you exercise your GDPR/CCPA right to erasure against
> L61: - Shared Rust LLM provider layer for reply classification and rebuttal generation.
> L62: - Local MCP HTTP JSON-RPC server with 35 catalogued tools and Bearer-token auth.

## 星数曲线

```mermaid
xychart-beta
    title "danieljustus/symaira-eraseme 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-18", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 14, 15, 16, 17, 17]
```

2026-11-28 11 → 2026-12-27 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4bfec5afc59e` · [字段定义](../../DATASET.md)*
