# edgethink00/drifty

⭐ 63 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/edgethink00/drifty) · [官网](https://drifty.so) · 组织维护

**Mac/Windows 用户的自动时间追踪桌面应用，AI 命名工作块**

Drifty 记录用户的 Apps 与浏览器标签，AI 为每段时间块命名并标记为专注/分心/中性；项目计时只需描述一次项目即可自动填充，分心时 Companion 卡片提供提醒选项。AI 运行方式包括本地 AI、自定义端点、Claude Code、Codex CLI、自带 OpenAI/Anthropic/OpenRouter 密钥或 Drifty Cloud。数据本地存储，仅在分类/同步等功能触发时外发最小化字段。桌面端为 Tauri 2 应用，仓库不含云服务与 iPhone 端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动记录 Apps 与标签，AI 命名工作块并标注 focus/drift
- 多种 AI 运行方式：本地 AI、自定义端点、自带密钥或 Drifty Cloud
- MCP/Agent skill 支持 Claude Code 等 agent 读取追踪记录
- 本地优先：无登录时追踪、本地历史与自有 AI 连接均可使用

## 适用场景

- 不想手动记账地统计各项目花费的时间
- 追踪专注/分心并在分心时获得提醒
- 用 Claude Code 等 agent 查询自己的时间记录
- 隐私敏感场景下将活动历史保留在本机

## 场景标签

 · 领域:效率工具/个人数据

## 证据(README 行号)

> L3: AI time tracker for Mac and Windows.
> L10: Drifty records your apps and tabs. AI names each block of work and marks it focus or drift.
> L75: Without Supabase settings a source build runs signed out: tracking, local

## 星数曲线

```mermaid
xychart-beta
    title "edgethink00/drifty 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 68
    line [5, 8, 10, 11, 15, 17, 33, 39, 43, 45, 46, 47, 51, 53, 55, 57, 59, 60, 62, 63, 63]
```

2026-11-25 5 → 2026-12-24 63（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `37fd7a8d875e` · [字段定义](../../DATASET.md)*
