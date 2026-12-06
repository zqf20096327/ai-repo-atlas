# BigFatFish4Wm/PwA

⭐ 3 · C# · NOASSERTION · 推送 2026-10-31 · [GitHub](https://github.com/BigFatFish4Wm/PwA) · [官网](https://github.com/BigFatFish4Wm/PwA) · 个人维护 · 中文 README

**让 AI 助手陪玩杀戮尖塔 2 的桥接 Mod 与工具世界**

PwA 由两部分组成：PwABridge Mod 把《杀戮尖塔 2》游戏窗口的状态与 34+ 原子动作经本机 MCP/HTTP 暴露；cortico-world-pwa World 将其翻译为 Coopanion 助手可调用的工具（sts2_view/act/plan 等）。Mod 只提供动作不做决策，支持单人及本机双窗口联机（host/client 端口自动分配），提供自动收金币、自动结束回合等省调用选项。适配游戏 v0.111.0（Windows/Steam），release 提供现成 zip。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mod 将游戏状态与 34+ 原子动作暴露为本机 MCP/HTTP 接口
- World 侧提供 sts2_view/sts2_act/sts2_plan 等 8 个工具
- 本机双窗口联机，共享状态（回合/阵营/敌人血量）同步
- 自动收金币/药水、无牌可出自动结束回合（可关闭）

## 适用场景

- 让 Coopanion 助手帮我打杀戮尖塔 2
- 本机双窗口和 AI 助手联机对局
- 想手打时随时接管，只在需要时让助手操作

## 场景标签

 · 领域:游戏/AI 助手集成

## 证据(README 行号)

> L3: 让 AI 助手（Coopanion 的「汐」）陪你打《杀戮尖塔 2》：**Mod** 把一个游戏窗口的状态和原子动作暴露成本机 MCP / HTTP，**World** 把它们翻译成助手能调用的工具。Mod 只提供动作、不做决策；单
> L36: 2. 让助手用 `sts2_view` 看局面、`sts2_act` 出牌、`sts2_plan` 连做几步；

## 星数曲线

```mermaid
xychart-beta
    title "BigFatFish4Wm/PwA 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `8676306c071a` · [字段定义](../../DATASET.md)*
