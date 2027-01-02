# cypherstead/cypherstead

⭐ 3 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/cypherstead/cypherstead) · [官网](https://cypherstead.xyz) · 个人维护

**本地运行的私有 AI agent：读你的文件、按规则行事、每步需批准**

运行在用户自己电脑上的桌面 AI agent 应用，无账号无追踪：读取用户指定文件夹中的文件（含 .docx/.xlsx/.pptx）作答，写文件、记忆、定时任务均需用户确认。通过 Ollama 接入本地模型，或用 OpenAI 风格 API 接入在线服务。附带语音输入（whisper.cpp 转写）、诈骗消息检测、Binance 模拟/实盘交易辅助、Robinhood Chain 钱包交易门控（MCP 接入）。限制：不能执行命令、浏览网页、发消息或读 PDF。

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

- 本地优先：文件读取与 whisper.cpp 语音转写均在用户 PC 上完成
- 支持 ollama.com/library 中标记 tools 的本地模型，或任何 OpenAI 风格 API 的在线服务
- 每个写文件/记忆/交易动作都需用户批准，门控决策用 Ed25519 签名留痕
- 通过 MCP 暴露四个 gate 工具供其他 agent 接入，且无一可自行批准

## 适用场景

- 在自己电脑上用本地模型处理私人文件并生成 Word/Excel/PPT
- 接入 Binance 用模拟资金回测与练习交易策略
- 为持有钱包的 agent 设置交易门控规则与人工审批

## 场景标签

`AI 助手` `语音识别` `金融量化` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L3: A private AI agent that runs on your own computer. Bring any model you like.
> L5: It reads the files in one folder you choose, answers from them, writes files after you say yes, remembers what you a
> L20: 4. Your browser opens `http://127.0.0.1:4321`. Go to **Model**, download one, and start chatting.

## 星数曲线

```mermaid
xychart-beta
    title "cypherstead/cypherstead 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c525c9993a90` · [字段定义](../../DATASET.md)*
