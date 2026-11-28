# studie-tech/TheNinjaRPG

⭐ 106 · TypeScript · 推送 2026-11-27 · [GitHub](https://github.com/studie-tech/TheNinjaRPG) · [官网](https://www.theninja-rpg.com) · 组织维护

**网页忍者游戏的官方源码，供开发者本地搭建运行**

TheNinja-RPG.com 游戏的官方源码仓库，技术栈为 Next.js/T3（Clerk 认证、tRPC、Drizzle ORM、Planetscale/数据库、Redis）。README 提供本地开发流程：注册外部服务账号、配置 .env、通过 Makefile 命令安装 Bun 依赖、建表、填充种子数据并启动开发服务器；支持并行 Git worktree 后台服务器管理与测试套件。AI 推理经由 Replicate 服务接入，标记为可选。注意：源码无许可证声明，保留排他版权，不允许大量网络副本传播。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Makefile 一键式本地搭建流程（setup/install/dbpush/seed/start）
- 支持并行 Git worktree 的后台开发服务器管理（dev-up/dev-status/dev-down）
- 提供 5 种游戏与欢迎页布局设计，可在设置中选择
- AI 推理通过 Replicate 可选接入

## 适用场景

- 本地搭建并运行 TheNinja-RPG 游戏站点
- 为该游戏贡献代码或研究其 T3 技术栈实现
- 开发者在真实游戏代码库中学习 Next.js/tRPC/Drizzle 协作方式

## 场景标签

 · 领域:游戏/娱乐

## 证据(README 行号)

> L11: - https://replicate.com/ - for AI inference (optional)
> L3: This is the official source code for the game www.TheNinja-RPG.com.

## 星数曲线

```mermaid
xychart-beta
    title "studie-tech/TheNinjaRPG 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-28", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-28"]
    y-axis "stars" 103 --> 107
    line [104, 105, 106, 104, 106, 106]
```

2026-10-26 104 → 2026-11-28 106（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `05f94f551b18` · [字段定义](../../DATASET.md)*
