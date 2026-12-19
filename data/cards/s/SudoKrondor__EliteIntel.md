# SudoKrondor/EliteIntel

⭐ 158 · Java · GPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/SudoKrondor/EliteIntel) · 组织维护

**面向 Elite Dangerous 玩家的 AI 语音助手与数据分析**

Elite Intel 将玩家的语音连接到游戏操作：无需记忆指令语法，由 AI 解析自然语言并执行，覆盖飞船系统、航线规划、贸易、探索、外生物学与任务处理，并基于游戏日志与 Spansh/EDSM/EDDN 实时数据给出装载分析与信号解读。语音识别用 Parakeet，LLM 可在本地 LM Studio 运行或接入云服务，语音合成用 Supertonic-3，整条流水线可离线运行。必须配置语言模型；支持 Windows 与 Linux，另附按键编辑器 BindForge、HUD 覆盖层等工具。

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

- 自然语言语音控制，无指令清单
- 全流水线可本地离线：Parakeet + LM Studio 本地 LLM + Supertonic-3 语音
- 可接入 Anthropic/OpenAI/xAI/Gemini/DeepSeek 云端 LLM
- 附带 BindForge 按键编辑备份、HUD 覆盖层、多语言支持

## 适用场景

- 飞行中用语音控制飞船系统与航线规划
- 获取基于实时数据的装载与系统信号分析
- 离线环境下运行本地模型驱动语音助手

## 场景标签

`语音 Agent` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **AI voice assistant for Elite Dangerous.** Speak naturally, fly better.
> L13: The whole pipeline can run offline on your own PC: Parakeet speech recognition, a local language model in LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "SudoKrondor/EliteIntel 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19"]
    y-axis "stars" 150 --> 159
    line [151, 152, 154, 155, 156, 157, 158]
```

2026-11-20 151 → 2026-12-19 158（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ebc5e07b4c0d` · [字段定义](../../DATASET.md)*
