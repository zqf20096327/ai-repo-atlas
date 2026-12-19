# qianhaoq/dota2.ai

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**给 Dota 2 玩家的赛后复盘 AI 教练：证据先行**

读取 Valve / Perfect World 的 .dem 比赛录像，解析为紧凑 trace，由 23 个事实查询工具与代码级验证（verifyReview）核对其中的时间戳、数值与引用后，生成本场比赛的复盘结论、改进打法与出装建议。提供 Web、JSON API、CLI 与 MCP 四种使用方式，输出支持英语、简体中文、俄语与西班牙语，仓库内置一场真实比赛的可本地运行的演示（无需 API key、零网络）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 .dem 录像生成 ~250 KB trace，23 个查询工具供 AI 模型检索
- 代码强制验证：无支撑的句子修复一轮后丢弃，证据卡片从 trace 重算
- 支持 Web、JSON API、CLI、MCP 四种接入方式与四语言输出
- 内置机制知识库编译与黄金 rubric 评测脚本

## 适用场景

- 复盘输掉的比赛，看 KDA 背后哪些团战和决策出了问题
- 查询英雄、道具在当前补丁的机制数值来规划出装
- 组队玩家生成五人队伍的比赛回顾
- 通过 MCP 或 CLI 把赛后分析接入自己的工作流

## 场景标签

 · 领域:游戏/电竞分析

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v162`). Instead of guessing from end-of-game KDA, it downloads a
> L59: dota2.ai architecture: Valve/Perfect World .dem replay distilled into a ~250 KB trace, investigated by 23 lookup to
> L63: 3. **Code-Enforced Verification (`lib/agent/review/verify.js`)**: Every timestamp, stat, item share, and `ref` is v

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 40
    line [13, 27, 30, 31, 32, 33, 34, 35, 37, 38]
```

2026-12-02 13 → 2026-12-19 38（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `bd1faadeb203` · [字段定义](../../DATASET.md)*
