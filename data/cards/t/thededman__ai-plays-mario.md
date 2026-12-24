# thededman/ai-plays-mario

⭐ 6 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/thededman/ai-plays-mario) · 个人维护

**在 Mac 本地用强化学习与 LLM 教练自学玩《超级马里奥兄弟》的项目**

一个在 Apple Silicon Mac 上本地运行的强化学习演示工程：8 个模拟器并行采集经验，PPO 网络通过像素与游戏内存信息学习逐关通关 1-1 到 8-4（无 warp）。本地 Qwen 模型经 Ollama 充当教练，每 5 分钟检查训练数据、解释问题并可在固定限额内调整训练参数，卡关时可请求人类示范训练。提供基于浏览器的 CRT 风格查看器，展示实时画面、网络热力图、速通面板与录像回放。需用户自备游戏 ROM，无云端与账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 模拟器并行 + PPO 强化学习，读取像素帧、按键状态与最近敌人位置
- 本地 Qwen 模型（经 Ollama）作为教练，可调整训练并受固定限额约束
- 支持人类示范训练（TRAIN）与 Xbox 手柄接管
- 浏览器查看器含网络可视化、注意力热力图、幽灵竞速与 MP4 生成

## 适用场景

- 在自有 Mac 上观察强化学习从零学会逐关通关
- 通过人工示范干预 AI 卡关的关卡
- 生成从初通到最快通关的进化对比视频

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5:  A small neural network teaches itself Super Mario Bros. on a Mac, and you watch it learn
> L61: - **It learns by trying.** It's rewarded for getting further right and for reaching the flag, more the more time is
> L67: - **A coach keeps an eye on it.** A local **Qwen 3.6** model (through Ollama) checks training every 5 minutes, or w

## 星数曲线

```mermaid
xychart-beta
    title "thededman/ai-plays-mario 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-04 4 → 2026-12-24 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `e876a7041f9d` · [字段定义](../../DATASET.md)*
