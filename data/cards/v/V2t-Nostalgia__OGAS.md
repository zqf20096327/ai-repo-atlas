# V2t-Nostalgia/OGAS

⭐ 28 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/V2t-Nostalgia/OGAS) · [官网](https://github.com/V2t-Nostalgia/OGAS#readme) · 个人维护 · 中文 README

**让 AI 代理持续治理《群星》帝国的桌面应用**

面向《群星》玩家/Mod 社区的 AI 治理工具：读取游戏存档状态，由多个部门 Agent（经济科研、舰队、外交等）在授权范围内提出行动，经 Execution Broker 校验权限、候选有效性与快照新鲜度后，通过注入游戏进程的原生运行时在主线程构造并提交 Command，再对照后续存档核验效果。支持接管并归还游戏 AI 帝国、BYOA 外部 Agent 经本地 HTTP API/MCP 接入，160 种行动需逐项存档核验（当前 217/238 通过）。仅支持 Windows、Stellaris 4.6.2 特定构建，原生运行时不开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 160 种玩家帝国行动，经引用-执行-存档回查闭环核验
- Execution Broker 按权限/有效性/快照新鲜度把关每条命令
- Vendor-neutral 模型绑定：OpenAI 兼容端点与 Anthropic Messages API
- BYOA：任意能发 HTTP 或说 MCP 的 Agent 可接入本地 API 代管帝国

## 适用场景

- 让 AI 在整场战役中持续治理自己的帝国
- 接管一局游戏中的 AI 帝国代为运营后再归还
- 把自己的 Agent 接入工具目录与决策窗口代提计划/行动

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Specialist AI agents for sustained empire governance in **Stellaris**.
> L28: |Models|Vendor-neutral: OpenAI-compatible endpoints (Chat Completions / Responses) and the Anthropic Messages API|M

## 星数曲线

```mermaid
xychart-beta
    title "V2t-Nostalgia/OGAS 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-21 26 → 2026-12-20 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `22830bb676e6` · [字段定义](../../DATASET.md)*
