# SudoKrondor/EliteIntel

⭐ 157 · Java · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/SudoKrondor/EliteIntel) · 组织维护

**面向 Elite Dangerous 玩家的 AI 语音助手与数据分析工具**

为 Elite Dangerous 游戏设计的语音助手：用户自然语言说出需求，系统调用 LLM 解析并执行舰船系统控制、航线规划、贸易、探索、外生物学与任务等操作，并基于游戏日志与 Spansh/EDSM/EDDN 实时数据给出装备与信号分析。语音识别用 Parakeet，语音合成用 Supertonic-3，语言模型可选 LM Studio 本地运行或 Anthropic/OpenAI/xAI/Gemini/DeepSeek 云服务。附 BindForge 按键配置编辑、HUD 叠层、点歌机等附加工具。需语言模型方可使用；不读游戏内存、不注入进程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言语音控制游戏内舰船与任务，无需记忆指令列表
- 可全离线本地运行（Parakeet 语音识别 + LM Studio 本地 LLM + Supertonic-3 语音）
- 基于游戏日志与 Spansh/EDSM/EDDN 实时数据做装备与信号分析
- 附 BindForge 按键配置编辑与备份、HUD 叠层等附加工具

## 适用场景

- 游戏中用语音操作舰船系统、规划航线与贸易路线
- 离线在本地 GPU 上运行全套语音助手管线
- 为每艘舰船配置不同的语音与个性
- 在游戏外编辑备份键盘/HOTAS 按键配置

## 场景标签

`语音 Agent` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **AI voice assistant for Elite Dangerous.** Speak naturally, fly better.
> L7: Elite Intel connects your voice to your ship. There are no command lists to memorize and no syntax to learn: say wha
> L25: > ⚠️ **A language model is required.** Elite Intel is the voice and the hands, and the LLM is the brain. Choose a

## 星数曲线

```mermaid
xychart-beta
    title "SudoKrondor/EliteIntel 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 150 --> 158
    line [151, 152, 154, 155, 156, 157, 157]
```

2026-11-19 151 → 2026-12-18 157（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `52bfbb08b231` · [字段定义](../../DATASET.md)*
