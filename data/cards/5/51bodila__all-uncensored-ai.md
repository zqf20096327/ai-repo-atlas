# 51bodila/all-uncensored-ai

⭐ 10,174 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/51bodila/all-uncensored-ai) · [官网](https://0xcodila.com/uncensored-ai/) · 个人维护

**一条命令检测硬件并装好本地无审查模型的 CLI 安装调优工具**

uai 是一个命令行工具：读取 GPU、RAM、磁盘空间后，从上百个排名模型（含去审查版与原版）中挑选适配本机的模型，安装 Ollama 并按可用内存调整上下文（8K–64K），生成 my-ai 供终端或 Ollama 应用对话。附带 uai test（20 个易拒答问题）、compare、fit、pick 等子命令，并支持通过 ollama launch 在 15 个编码 agent 中调用本地模型。依赖 Python 3.9+，设置完成后离线运行；另为手机提供 PHONE.md 文件指引与 PocketPal AI 步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GPU/RAM/磁盘后自动挑选并安装适配模型，按内存调整 8K–64K 上下文
- uai test 用 20 个常见拒答问题测评，uai compare 对比两模型回答
- 一条命令在 15 个编码 agent 中接入本地模型（ollama launch）
- 支持 PocketPal AI 手机方案与 GrokBot 桥接

## 适用场景

- 在本机离线运行一个无内容审查的本地模型
- 不想手动比较上百个模型与量化版本，让工具按硬件自动选择
- 让已有的编码 agent 使用自己的本地模型回答
- 为 iPhone/Android 找到适配内存的模型文件并按步骤运行

## 场景标签

`推理引擎` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: Cloud AIs refuse or hedge on plenty of harmless questions, and every chat goes to their servers. Choosing a local u
> L14: - It installs Ollama and the model, then builds `my-ai` with a context sized to your free memory (8K to 64K).
> L96: 3. It installs Ollama and the model, tunes it, tests the speed, and you chat in the terminal (`ollama run my-ai`) o

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/all-uncensored-ai 星数(近 21 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1722 --> 10734
    line [2473, 5288, 5912, 6354, 6839, 7045, 7357, 7899, 8118, 8235, 8347, 8416, 8511, 8598, 8667, 8777, 8849, 9611, 9857, 9983, 9983]
```

2026-12-12 2,473 → 2027-01-02 9,983（+7,510）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d44b44ee54cc` · [字段定义](../../DATASET.md)*
