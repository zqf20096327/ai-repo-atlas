# nmzqe/hesper-agent-for-ios

⭐ 3 · Swift · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/nmzqe/hesper-agent-for-ios) · 个人维护 · 中文 README

**无后端的 iOS 原生 Agent 应用：自带 Key 接模型服务并调用工具**

用 Swift 6/SwiftUI 编写的原生 iOS/iPadOS Agent 应用，不经过任何后端服务器：用户自行配置模型服务商（官方接口、中转、自建或局域网本地模型），对话、记忆与文件均存本机。除对话外可在设备上调用工具：隔离沙箱运行 JavaScript、读写对话文件夹文件、操作内置浏览器、SSH 执行命令、创建提醒和闹钟、检索历史对话。工具执行默认先请求用户确认，API Key 存系统钥匙串。源码用 Xcode 本地编译，另在中国大陆 App Store 提供上架版（Agent 模式为内购）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 10 种请求格式，含模型能力探测与 Token 用量统计
- Agent 工具集：断网代码沙箱、虚拟文件夹、内置浏览器、SSH、提醒闹钟
- 每次工具调用显示意图说明，高危操作前出询问卡
- 长期记忆与上下文压缩，压缩不删原始消息

## 适用场景

- 在 iPhone/iPad 上用自己的 API Key 接模型服务跑 Agent 任务
- 让 Agent 在设备上处理 Excel/PDF 等文件并导出
- 局域网内接入本地模型进行离线对话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  Hesper 是一款用 Swift 编写的原生 iOS Agent，接入你自己配置的模型服务，在 iPhone 和 iPad 上调用工具完成任务。
> L22: Hesper 接入用户自己的模型服务（官方接口、中转服务、自建服务，或同一局域网内电脑上运行的本地模型）。除对话外，它可以在 iPhone、iPad 上调用工具完成任务：运行代码、读写文件、操作内置浏览器、创建提醒和闹钟、检索历史

## 星数曲线

```mermaid
xychart-beta
    title "nmzqe/hesper-agent-for-ios 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `90ada78f288f` · [字段定义](../../DATASET.md)*
