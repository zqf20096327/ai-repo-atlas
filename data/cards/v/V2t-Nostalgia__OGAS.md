# V2t-Nostalgia/OGAS

⭐ 30 · Python · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/V2t-Nostalgia/OGAS) · [官网](https://github.com/V2t-Nostalgia/OGAS#readme) · 个人维护 · 中文 README

**让 AI 代理治理 Stellaris 帝国的桌面工具**

面向 Stellaris 玩家的 AI 治理工具：读取存档与游戏状态，按部门（经济科研、舰队、外交等）绑定模型并维持持久计划，通过注入游戏进程的原生运行时在主线程构造并提交命令，支持 160 种帝国行动；执行采用先报价后执行、事后对账存档回执的机制，并按版本精确匹配游戏构建，不匹配则保持只读。提供 Windows 安装包，源码运行需 Python 3.11+ 与正版游戏；原生运行时未开源，仅随安装包以编译文件分发。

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

- 160 种帝国行动的代理执行，含报价-执行-回执对账流程
- 原生运行时注入游戏进程，非模拟键鼠输入
- 厂商中立的模型接入（OpenAI 兼容端点与 Anthropic Messages API）
- BYOA：任何能发 HTTP 或说 MCP 的 agent 可通过本地 API 接入

## 适用场景

- 让 AI 代管整个帝国战役进程并按授权执行操作
- 接管并治理单局游戏中的 AI 帝国
- 把自己的 agent 通过本地 API/MCP 接入作为部门代理

## 场景标签

 · 领域:游戏/AI 自动化

## 证据(README 行号)

> L5: Specialist AI agents for sustained empire governance in **Stellaris**.
> L28: |Models|Vendor-neutral: OpenAI-compatible endpoints (Chat Completions / Responses) and the Anthropic Messages API|M

## 星数曲线

```mermaid
xychart-beta
    title "V2t-Nostalgia/OGAS 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 30, 30]
```

2026-11-25 26 → 2026-12-24 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `f43311bf29b2` · [字段定义](../../DATASET.md)*
