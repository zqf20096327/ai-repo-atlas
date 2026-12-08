# qianhaoq/dota2.ai

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**Dota 2 玩家的赛后复盘教练：解析录像给出证据化分析**

面向 Dota 2 玩家的赛后复盘工具：下载并解析 Valve/Perfect World 的 .dem 录像为紧凑 trace，由 23 个事实查询工具配合机制知识库进行调查，代码级 verifyReview 校验每条时间戳、数字与引用，未获支持的句子被修复或丢弃，最终输出本场失误、可执行 playbook、团战曲线与战术地图。提供 Web、DeepSeek Harness 桌面插件、MCP Server、CLI 与 HTTP API 四种使用面，支持英/中/俄/西四语。许可为 PolyForm Noncommercial 1.0.0（非商用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 .dem 录像生成约 250KB trace，23 个 lookup 工具调查并由代码强制事实校验
- 四种使用面：Web、DeepSeek Harness 桌面插件、MCP Server、CLI/HTTP API
- 雾中/视野类声明被拒绝，缺失数据保持 null 并标注 gaps
- 跨补丁机制过滤（如 7.41f 场次不产生新补丁能力幻觉）

## 适用场景

- 复盘输掉或险胜的对局，找出门误与团战转折点
- 给五人车队跑三阶段复盘并生成对战海报 PNG
- 把复盘能力接入 Claude Code/Cursor 等 AI 助手（MCP）

## 场景标签

 · 领域:电子竞技/游戏分析

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v149`). Instead of guessing from end-of-game KDA, it downloads a
> L59: 2. **23 Fact & Mechanics Lookup Tools (`lib/agent`)**: Tools return facts, patch-verified mechanics references, and
> L60: 3. **Code-Enforced Verification (`lib/agent/review/verify.js`)**: Every timestamp, stat, item share, and `ref` is v

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 12 --> 33
    line [13, 27, 30, 31, 32, 32]
```

2026-12-02 13 → 2026-12-08 32（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `07787b8c970f` · [字段定义](../../DATASET.md)*
