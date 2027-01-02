# etkecc/baibot

⭐ 259 · Rust · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/etkecc/baibot) · 组织维护

**Matrix 聊天平台的 AI 机器人：在聊天中用文本/语音/图像生成**

由 etke.cc 开发的 Matrix 平台 AI 机器人，接入 OpenAI、Anthropic、Venice 及 OpenAI 兼容服务，可混搭不同模型。支持四种用途：文本生成对话（含读取房间消息、创建图像等机器人工具）、语音转文字、文字转语音、图像生成与编辑；并提供纯转写模式与纯语音模式。内置 Matrix 端到端加密、账号数据配置加密，按 provider 自动管理上下文窗口，可通过聊天命令在运行时修改配置。支持容器运行与二进制方式部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI/Anthropic/Venice 及 OpenAI 兼容服务，可混搭模型
- 四种能力：文本生成、语音转文字、文字转语音、图像生成/编辑
- 支持 Matrix 通信加密与账号数据存储配置加密
- 按 provider 自动裁剪旧消息的上下文管理，运行时聊天命令配置

## 适用场景

- 在 Matrix 房间里直接对话使用文本生成模型
- 把群里的语音消息批量转成文字
- 为 Matrix 用户提供文字转语音与图像生成功能

## 场景标签

`聊天机器人` `语音识别` `语音合成` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L4: 🤖 baibot is an AI (Large Language Model) bot for Matrix built by etke.cc (managed Matrix servers).
> L17:  - 💬 text-generation: communicating with you via text (though certain models may "see" images as well). While chatt
> L46: For a real installation, see the 🚀 Installation documentation which contains information on 🐋 Running in a containe

## 星数曲线

```mermaid
xychart-beta
    title "etkecc/baibot 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-27", "2027-01-02"]
    y-axis "stars" 256 --> 260
    line [257, 258, 259, 259]
```

2026-12-04 257 → 2027-01-02 259（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f380760e7479` · [字段定义](../../DATASET.md)*
