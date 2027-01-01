# gabrielmsantos/GameEducationAI

⭐ 5 · C# · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/gabrielmsantos/GameEducationAI) · [官网](https://github.com/gabrielmsantos/GameEducationAI) · 个人维护

**Unity+ASP.NET Core 自适应教育游戏框架**

面向教育游戏开发者的框架：Unity SDK 发布游戏观察数据，ASP.NET Core 后端评估证据、通过 BKT（贝叶斯知识追踪）更新玩家知识域，并返回类型化的干预指令。包含共享 C# 协议、观察处理管道、内存存储、HTTP API 与可替换的 LLM 插件层；默认由 LLM 决定是否干预，也可配置确定性阈值。提供 Docker Compose 启动与 Unity Package Manager 安装，内存实现仅用于开发，生产需自行接入持久化、认证与真实 LLM 提供方。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Unity SDK 发布观察、后端评估并返回类型化干预
- 内置 BKT 与 UCB1 自适应选择机制
- ILLMProvider 可替换为真实提供方适配器
- 提供 HTTP API 与 Docker Compose 启动方式

## 适用场景

- 为 Unity 教育游戏添加自适应学习机制
- 基于玩家答题证据做知识状态追踪（BKT）
- 用 LLM 判定何时向玩家施加教学干预

## 场景标签

 · 领域:教育/游戏开发

## 证据(README 行号)

> L3: Framework extensível para jogos educacionais adaptativos em Unity. O SDK Unity
> L4: publica observações do jogo; um backend ASP.NET Core avalia evidências,
> L15: - `src/GameEducationAI.Infrastructure`: LLM plugins e stores em memória

## 星数曲线

```mermaid
xychart-beta
    title "gabrielmsantos/GameEducationAI 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4e60ac618827` · [字段定义](../../DATASET.md)*
