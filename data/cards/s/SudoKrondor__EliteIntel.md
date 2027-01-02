# SudoKrondor/EliteIntel

⭐ 160 · Java · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/SudoKrondor/EliteIntel) · 组织维护

**面向 Elite Dangerous 玩家的语音 AI 助手，用自然语音操控飞船**

为游戏 Elite Dangerous 提供的 AI 语音助手：用户以自然语言说话，由 AI 解析意图并执行，覆盖飞船系统、航线规划、贸易、探索、外星生物学与任务等操作；基于游戏日志与 Spansh/EDSM/EDDN 实时数据生成负载分析与信号解读。管线可完全离线运行（Parakeet 语音识别 + LM Studio 本地 LLM + Supertonic-3 语音），也可接入云端服务；要求配置本地或云端语言模型。附 BindForge 按键编辑器、HUD 覆盖层与音乐点唱机，支持 Windows/Linux 与多语言。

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

- 语音→意图解析→游戏操作的全流程助手，无需记忆指令语法
- 可离线运行：Parakeet 语音识别 + LM Studio 本地 LLM + Supertonic-3 语音
- 基于游戏日志与 Spansh/EDSM/EDDN 实时数据生成分析
- 每艘飞船可配置独立语音与个性

## 适用场景

- 飞行中用语音控制飞船系统与航线规划
- 查询当前星系信号与装备配置分析
- 为不同飞船设置不同语音个性

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: **AI voice assistant for Elite Dangerous.** Speak naturally, fly better.
> L7: Elite Intel connects your voice to your ship. There are no command lists to memorize and no syntax to learn: say wha
> L13: The whole pipeline can run offline on your own PC: Parakeet speech recognition, a local language model in LM Studio

## 星数曲线

```mermaid
xychart-beta
    title "SudoKrondor/EliteIntel 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 151 --> 161
    line [152, 154, 155, 156, 157, 158, 159, 160, 160]
```

2026-12-04 152 → 2027-01-02 160（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5c826462a8d3` · [字段定义](../../DATASET.md)*
