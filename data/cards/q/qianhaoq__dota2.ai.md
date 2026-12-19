# qianhaoq/dota2.ai

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**AI 赛后复盘教练：解析 .dem 录像给 Dota 2 玩家逐条举证的复盘**

面向 Dota 2 玩家的赛后复盘工具（v149），从 Valve/Perfect World 的 .dem 录像提取约 250 KB 轨迹，用 23 个检索工具配合补丁级技能/物品机制知识库由 AI 模型调查，并在代码层校验每条时间戳、数字与引用，丢弃无证据的表述。提供 Web、桌面应用、MCP Server、CLI/HTTP API 四种使用方式，支持英/中/俄/西四种语言，另含跨场次玩家教练与基准百分位对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 .dem 录像生成 1 Hz 轨迹（走位、施法、战斗日志、视野等）
- verifyReview 代码校验所有时间戳与数字，无证据句子修复一轮后丢弃
- 23 个事实与机制检索工具，含跨补丁过滤的机制知识库
- Web/桌面/MCP/CLI 四种使用面，多语言输出

## 适用场景

- 复盘一场输掉或险胜的比赛，查证关键团战决策
- 绑定 Steam 账号追踪近 30 场排位习惯
- 在编程或 AI 助手里通过 MCP 查询复盘结果
- 脚本流水线批量调用 HTTP API 取复盘数据

## 场景标签

 · 领域:电竞/游戏分析

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v149`). Instead of guessing from end-of-game KDA, it downloads a
> L59: 2. **23 Fact & Mechanics Lookup Tools (`lib/agent`)**: Tools return facts, patch-verified mechanics references, and
> L60: 3. **Code-Enforced Verification (`lib/agent/review/verify.js`)**: Every timestamp, stat, item share, and `ref` is v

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c3ebd7e787ad` · [字段定义](../../DATASET.md)*
