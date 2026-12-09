# kayraucklnc/llm-encryptor

⭐ 3 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kayraucklnc/llm-encryptor) · 个人维护

**用本地 LLM 生成普通文本隐藏加密消息的隐写工具**

命令行/终端应用：将秘密消息先经 scrypt+AES-256 加密，再以词元级隐写编码进由本地 LLM 逐词生成的日常文本中，接收方用相同模型与密码还原。提供 Chat（两人经 ID 直连或 ntfy 中继通信）、Hide/Reveal 单条消息、四种密度与 compact/robust 两种格式，支持任意 Ollama 模型与一键式 hide/reveal 脚本命令。默认模型 qwen2.5:0.5b，双方须使用同一模型才能互读。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scrypt + AES-256（CCM/HMAC）先加密后隐写
- Compact 格式用模型词概率分布承载比特，Robust 格式用键控哈希、仅密码即可读取
- 通过 Ollama 支持任意本地模型，可自选密度与主题
- Chat 模式支持同网直连或自建 ntfy 中继

## 适用场景

- 在不引人注意的聊天文本中传递私密消息
- 把要外发的秘密以普通文章形式藏入文本文件
- 两台电脑间无服务器的点对点隐写通信

## 场景标签

 · 领域:安全/密码学工具

## 证据(README 行号)

> L3: **Hide a secret message inside an ordinary-looking text written by an AI.**
> L17:  model through Ollama. There is no server and no account;

## 星数曲线

```mermaid
xychart-beta
    title "kayraucklnc/llm-encryptor 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7d9508c8f76d` · [字段定义](../../DATASET.md)*
