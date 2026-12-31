# garv-seth/tachyhand

⭐ 6 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/garv-seth/tachyhand) · [官网](https://garv-seth.github.io/tachyhand/) · 个人维护

**macOS 全本地语音操控电脑的开源代理（OpenAI Skydive 替代）**

面向 Mac 用户的本地语音代理：语音输入经端上 SpeechAnalyzer 识别，4B 模型执行按键/点击、可选 9B 模型规划步骤并读图标，模型经 llama.cpp 的 llama-server 在本机运行，无云端调用与 API key。读辅助功能树而非流式截图以降低延迟；提供 MCP 接口供 Claude Code/Cursor 等客户端驱动；带应用白名单与危险操作 needs_review 机制。仅支持 macOS 26+ 与 Apple Silicon，长开放任务仍需更大模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音→按键 185ms、模型点击 78ms 的本地实时执行
- 4B 执行器 + 可选 9B 视觉规划器，经 llama-server 本地运行
- MCP 服务器模式，可被 Claude Code/Codex/Cursor 驱动
- 应用白名单、危险操作审批、注入文本不作指令等安全设计

## 适用场景

- 语音口述让 Mac 操作计算器、TextEdit 等原生应用
- 对话时自动在 Excalidraw 画架构图
- 本地人脸识别打名字标签且图像不出机
- 讲应用操作步骤时高亮按钮而不点击

## 场景标签

`语音 Agent` `GUI 自动化` `人脸识别` `推理引擎` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The open-source, fully local alternative to OpenAI Skydive.** Talk to your Mac and it uses your apps.
> L27: |Picks each click/key (executor)|Qwen3-4B-Instruct-2507, Q4_K_M (`qwen3:4b-instruct`) on llama.cpp|2.5 GB|

## 星数曲线

```mermaid
xychart-beta
    title "garv-seth/tachyhand 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-24 3 → 2026-12-31 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `95b7701be952` · [字段定义](../../DATASET.md)*
