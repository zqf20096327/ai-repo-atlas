# qianhaoq/dota2.ai

⭐ 32 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/qianhaoq/dota2.ai) · [官网](https://dota2.ai) · 个人维护 · 中文 README

**为 Dota 2 玩家提供基于录像证据的赛后复盘**

下载并解析 .dem 录像，生成约 250 KB 的 trace，由 agent 通过 23 个查询工具调查死亡、团战、技能释放、物品时机与目标，输出前用 verifyReview 代码门校验每个时间戳与数字，未支持的声明被修复或丢弃。提供 Web、DeepSeek Harness 插件、MCP server、CLI 与 HTTP API 四种使用界面，支持英语/简体中文/俄语三语输出。依赖录像存在；过期比赛可回退到 OpenDota 解析的降级复盘。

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

- 23 个查询工具调查解析后的录像 trace
- verifyReview 代码门校验每条声明，证据从 trace 重算而非来自模型输出
- Web/DSH 插件/MCP/CLI 四种界面，三语支持
- 2D 小地图时刻回放与一键跳转 Dota 2 客户端

## 适用场景

- 复盘自己比赛中的死亡与团战决策
- 绑定多个 Steam 账号查看跨场习惯与下一场焦点
- 基于版本补丁数据做阵容与胜率问答

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L12: Most Dota 2 tools stop at end-of-game KDA. **dota2.ai downloads and parses your actual `.dem` replay**, investigate
> L82: |**Tools give facts; the model judges**|No hard-coded rule picks "the main reason" or "whose fault". The agent rece
> L108: One pure review engine powers four surfaces — with full **English (`en`), Chinese (`zh`), and Russian (`ru`)** sup

## 星数曲线

```mermaid
xychart-beta
    title "qianhaoq/dota2.ai 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 12 --> 33
    line [13, 27, 30, 31, 32, 32]
```

2026-12-02 13 → 2026-12-07 32（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `4ac67314c883` · [字段定义](../../DATASET.md)*
