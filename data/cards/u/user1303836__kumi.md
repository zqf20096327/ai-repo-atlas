# user1303836/kumi

⭐ 54 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/user1303836/kumi) · 个人维护

**在 DAW 中协作的音乐制作 AI agent，读取项目、执行修改**

运行于终端的通用 AI agent，接入 Ableton Live、REAPER 和 Renoise：读取工程内容，按自然语言指令修改项目（节奏、路由、编组、导出等），监听音频结果并建立本地声音索引。每次变更记录于历史并支持撤销，Live 中额外保留保存版本备份。用户自选模型（订阅账号、API key 或本地运行时），音频分析默认本地进行。支持从 Hermes Agent 作为插件调用，提供 `kumi doctor` 诊断命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Ableton Live 12、REAPER 7+、Renoise 3.5+，三端能力一致
- 每次变更带历史记录与撤销，大规模修改前自动备份 Live Set
- 粘贴 YouTube 链接重建教程音色、音频转 MIDI、生成 VST3 预设、构建 Max for Live 设备
- 本地模型可选 Ollama、LM Studio、llama.cpp、vLLM 等 OpenAI 兼容服务

## 适用场景

- 用日常语言让 agent 修复混音中的频率冲突
- 从参考曲目出发迭代匹配音色
- 批量整理采样库并按相似度聚类映射
- 自动完成重命名、路由、冻结、导出等工程杂务

## 场景标签

 · 领域:音乐制作/AI agent

## 证据(README 行号)

> L14: **Kumi is a general-purpose AI agent that works alongside you in your DAW.** Kumi currently supports Ableton Live, 
> L79: Kumi is free and open source (MIT). You choose the model:
> L83: - **Local:** Ollama, LM Studio or any OpenAI-compatible server such as llama.cpp or vLLM, on hardware that can run 

## 星数曲线

```mermaid
xychart-beta
    title "user1303836/kumi 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 37 --> 55
    line [38, 39, 41, 43, 44, 45, 46, 47, 48, 49, 52, 54, 54]
```

2026-11-22 38 → 2026-12-21 54（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bed88dd481df` · [字段定义](../../DATASET.md)*
