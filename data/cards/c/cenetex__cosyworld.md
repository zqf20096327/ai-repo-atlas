# cenetex/cosyworld

⭐ 12 · JavaScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/cenetex/cosyworld) · 个人维护

**给多人/单人玩家的持久化 AI 卡牌 MUD 世界引擎**

以卡牌为交互形式的持久化共享世界引擎，运行的游戏为 Lonely Forest。规则核心确定性运行于 Rust 进程内的 QuickJS 沙箱（无文件系统/网络/时钟/随机），共享世界以 SQLite 日志存储，居民状态在离线后保留。对话由语言模型生成：托管环境读取 OpenRouter API key，本地可下载并运行固定版本的 gemma3 模型；无 key 时游戏仍可存档，语音部分显示占位符。可选 Chatterbox 语音服务依赖 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性规则核心与语言模型输出分离，生成台词不作为后续发牌状态
- 本地模式固定运行 gemma3:4b 或 gemma3:1b，模型缓存共享于 ~/.cosyworld/models
- 共享世界使用 SQLite 日志并保留规则版本以复现旧存档
- 分支变更预算限制为 400 行手写代码并带规则测试

## 适用场景

- 与朋友在同一个持久化房间内玩卡牌世界游戏
- 离线用本地模型在自己机器上跑对白
- 以回放方式核验某次出牌与状态记录一致

## 场景标签

 · 领域:游戏/AI 叙事

## 证据(README 行号)

> L41: CosyWorld is a solo and shared card world with a hard boundary between a deterministic rules core and a language mo
> L22: `npm run dev` builds the server and serves http://127.0.0.1:3102/. On a Mac it also tries to open that URL. Use `np

## 星数曲线

```mermaid
xychart-beta
    title "cenetex/cosyworld 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-02 12 → 2026-12-08 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `4612a782e30c` · [字段定义](../../DATASET.md)*
