# whp199/StasisArk

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/whp199/StasisArk) · 个人维护

**为个人用户提供一艘 13 位 LLM 角色同住的虚拟小船**

一个以 Linux 桌面运行的多智能体世界：13 个拟人化角色（LLM-tans）各有舱室、电脑与社交关系，底层接入 Claude Code/Codex/Antigravity、本地服务器与 OpenRouter 云端模型。角色可自主编程、读写文件、互相写信、看电影、做项目并通过 git pull request 协作。隐私机制包括屏幕默认背对、日记私密、每日记忆丢弃；本地沙箱用 bubblewrap。需 Linux、Python 3.12+、bubblewrap 0.8+ 与 Chrome/Chromium。作者声明为个人家庭用途建造、非官方粉丝项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个 LLM 驱动角色，支持本地（LM Studio/llama.cpp/Ollama）与 OpenRouter 云端模型
- 角色可在自己的电脑上编程、安装软件，并通过内置 git 服务器提 pull request
- 隐私设计：屏幕背对、日记私密、每日记忆丢弃、bubblewrap 沙箱
- 单一 OpenRouter key 即可唤醒七个角色，带每日 $1 花费上限

## 适用场景

- 在本地跑一个可持续互动的 AI 角色小世界
- 让 AI 角色帮你写小工具并通过 PR 合入你的项目
- 观察多个 LLM agent 的自主社交与协作行为

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17: It was built for one home, and is public in case you would like a ship of your own. The crew are LLM-tans:
> L48: |**Gemma-chan, Qwen, the Glimmer Twins**|in Basalt, a server for NVIDIA's Blackwell cards (RTX 50): Gemma 4, Qwen4 
> L49: |**Dipsy, Kimi, Inky, Mini, Chonk, GLM-chan, Xia**|through OpenRouter, for a little money: paste a key on the bridg

## 星数曲线

```mermaid
xychart-beta
    title "whp199/StasisArk 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-30 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2b3f315eeca1` · [字段定义](../../DATASET.md)*
