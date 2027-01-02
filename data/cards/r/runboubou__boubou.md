# runboubou/boubou

⭐ 105 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/runboubou/boubou) · [官网](https://runboubou.com) · 组织维护

**本地语音 AI 运行时：让应用、游戏与机器人共享本地语音模型**

BouBou 是一个在本地运行语音与语言模型的开源运行时，通过本地 API（127.0.0.1:2682）让多个应用共享同一模型文件。CLI 可直接执行语音检测、语音转文本、文本转语音、语音克隆与实时会话；模型首次使用时自动下载，之后可离线运行，无需账号或云端 API key。提供 Desktop、CLI 与 Server 三种入口，并含 Game Link（Lua 协议）供游戏模组接入。macOS/Windows 有安装包，Linux 提供 deb/rpm/tar.gz。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一本地 API 供应用、游戏、机器人共享模型与文件
- 支持语音检测、转写、合成、语音克隆与可打断的实时会话
- 模型首次使用自动下载，之后可完全离线运行，无需账号/API key
- Game Link 提供游戏模组接入（Lua 客户端/文件协议）

## 适用场景

- 为应用和机器人接入本地语音识别与合成能力
- 离线转写语音消息或让电子书旁白朗读章节
- 给游戏角色添加本地语音对话（如 Project Zomboid 模组）
- 构建可用语音控制智能家居的本地语音助手

## 场景标签

`语音 Agent` `语音识别` `语音合成` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L5:  BouBou is an open-source runtime for local voice AI.
> L6:  Run speech and language models on your computer. Share them across apps through one local API.
> L68: Apps connect to the local API at `https://127.0.0.1:2682`. Choose one way to start it.


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `abc0b30008cf` · [字段定义](../../DATASET.md)*
