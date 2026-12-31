# cypherstead/private-ai-agent

⭐ 6 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/cypherstead/private-ai-agent) · 个人维护 · 中文 README

**本地运行的私人 AI 助手：读写文件、记忆、防诈骗**

名为 Pigent 的私人 AI 助手，运行在用户自己的电脑上，读取指定文件夹内的文本/Office 文件作答，写文件、保存记忆、设任务需逐次确认；内置本机防诈骗检查引擎与 whisper.cpp 离线语音输入。支持 Ollama 本地模型或任意 OpenAI 风格 API 在线服务。无需 npm install，Windows/macOS/Linux 通过启动脚本运行，浏览器访问 4321 端口。不能执行命令、浏览网页或读取 PDF；真实交易仅建议、需逐单批准。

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

- 本地模型（Ollama）或自带 API key 的在线服务均可接入
- 写文件/存记忆/定时任务均需用户确认，无账号无追踪
- whisper.cpp 离线语音转文字，声音不保存
- Binance 模拟盘策略回测与经批准的现货下单

## 适用场景

- 在本地文件夹上问答并生成 Word/Excel/PPT 文件
- 用本机引擎检查可疑消息是否为诈骗
- 用模拟资金测试交易策略再小额定投现货

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A private AI agent that runs on your own computer. Bring any model you like.
> L5: It reads the files in one folder you choose, answers from them, writes files after you say yes, remembers what you a
> L16: 2. For a private model, install Ollama and open it.

## 星数曲线

```mermaid
xychart-beta
    title "cypherstead/private-ai-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-30 6 → 2026-12-31 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `182742aa76ec` · [字段定义](../../DATASET.md)*
