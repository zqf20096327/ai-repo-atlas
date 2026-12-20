# qianhaoq/dota2.ai

⭐ 38 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**Dota 2 玩家的赛后复盘教练：读取录像逐句给出证据**

dota2.ai 读取 Valve/Perfect World 的 .dem 录像文件，解析为紧凑 trace 后由 23 个事实查询工具与补丁版本匹配的技能/物品机制库配合模型进行调查，并用确定性代码校验输出中的每个时间戳、数字与引用，不成立的句子经一轮修复后丢弃。提供 Web、JSON API、CLI 与 MCP 四种使用方式，支持英语/简体中文/俄语/西班牙语，附带社区讨论、PvE 攻略页面与匿名论坛。本地演示无需 API key 与网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 .dem 录像生成约 250 KB trace，23 个查询工具配合模型调查
- 代码级验证输出证据，未知数据保留为 null/gaps，拒绝迷雾/视野类断言
- Web/JSON API/CLI/MCP 四种接入方式，多语言输出
- 补丁版本过滤机制按录像补丁版本匹配技能/物品条目

## 适用场景

- 复盘自己输掉或险胜的对局，查看关键时刻的逐项证据
- 通过 Steam 好友码列出公开战绩中的 Midway 记录并一键复盘
- 自托管用于查询比赛 ID 或上传录像做赛后分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: **dota2.ai** is an AI-native Dota 2 replay coach (`v165`). Instead of guessing from end-of-game KDA, it downloads a
> L64: 2. **23 Fact & Mechanics Lookup Tools (`lib/agent`)**: Tools return facts, patch-verified mechanics references, and
> L65: 3. **Code-Enforced Verification (`lib/agent/review/verify.js`)**: Every timestamp, stat, item share, and `ref` is v

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 11 --> 40
    line [13, 27, 30, 31, 32, 33, 34, 35, 37, 38, 38]
```

2026-12-02 13 → 2026-12-20 38（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `7e1c66e63e6e` · [字段定义](../../DATASET.md)*
