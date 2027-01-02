# WebWalker3D/Emergent-Worlds

⭐ 8 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/WebWalker3D/Emergent-Worlds) · [官网](https://civ.kairo.icu/) · 个人维护

**观看 100 个 LLM 居民自主演化文明并记录每次决策**

基于 generative-agents 思路的文明模拟：100 名由本地 LLM 驱动的居民每人每回合收到独立请求（个人状态快照、记忆、可用行动），由单一本地模型 Qwen3-4B 经 llama.cpp 生成决策。应用提供浏览器观察器，流式展示模型响应，完整保存提示词、回忆、原始响应、验证尝试与理由，数据落 SQLite。启动器 Go 负责下载模型与推理引擎（2.5 GB）、校验哈希、缓存后可离线运行；支持投放资源干预、存档备份与远程 SSH 观察。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个居民每回合独立请求本地模型，保留完整决策日志（提示词/记忆/响应/理由）
- Go 启动器下载 2.5 GB 模型与推理引擎并校验 SHA-256，缓存后可离线运行
- 居民可发明工具、投票立法、迁移定居，从农耕时代推进到太空时代
- 世界状态、个人快照与效果账本存入 SQLite，支持备份迁移

## 适用场景

- 观察 LLM 多智能体社会中关系、技术与法律的涌现过程
- 研究生成式智能体的记忆与决策机制
- 本地离线运行一个小型文明模拟世界

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Watch 100 people build a civilization, one decision at a time.** A grower can leave the orchard to finish a waterm
> L77: - **One shared model, one decision per living person.** Qwen3-4B-Instruct-2507, Q4_K_M runs locally through llama.c

## 星数曲线

```mermaid
xychart-beta
    title "WebWalker3D/Emergent-Worlds 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-31 7 → 2027-01-02 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `bd9a7426fcfb` · [字段定义](../../DATASET.md)*
