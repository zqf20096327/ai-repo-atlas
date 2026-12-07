# carlassmann/tilly

⭐ 68 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/carlassmann/tilly) · [官网](https://tilly.social) · 个人维护

**离线优先的关系日志 PWA，带 AI 助手记录人际往来**

开源关系日记应用，用于记录与追踪与亲友相关的重要事项并及时跟进。基于 React PWA 构建，数据在浏览器端加密后经 Jazz 分布式同步，支持离线使用与多人实时协作；认证使用 Clerk，推送通知用 VAPID 密钥，部署目标为 Vercel 并提供 Cloudflare 适配器。AI 部分为 Tilly Chat：将对话内容整理为记忆与提醒，是唯一需要联网的功能，需自行提供 Google Gemini API key。提供 tilly.social 托管服务（30 天试用+Plus 订阅），也可自托管；数据支持 JSON 导入导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端加密 + Jazz 离线优先分布式同步，支持实时协作
- Tilly Chat 将对话转为有组织的记忆与提醒
- 完整 JSON 导入导出，可迁移到自托管版本
- 提供 Vercel 与 Cloudflare 两种部署路径

## 适用场景

- 记录朋友提到的重要事项并定时提醒跟进
- 在无网络环境下继续记录人际关系笔记
- 自托管一份属于自己的关系日志服务

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: Tilly is an open-source relationship journal that helps you stay connected with the people who matter most. Built as
> L55: - **AI**: AI SDK with Google
> L64: **Offline-First**: All data syncs through Jazz and works offline. AI assistant is the only feature requiring an act

## 星数曲线

```mermaid
xychart-beta
    title "carlassmann/tilly 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-15", "2026-11-19", "2026-11-29", "2026-12-07"]
    y-axis "stars" 64 --> 69
    line [65, 66, 67, 68, 68]
```

2026-11-07 65 → 2026-12-07 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f902d8acceeb` · [字段定义](../../DATASET.md)*
