# AssemblyAI/assemblyai-node-sdk

⭐ 77 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AssemblyAI/assemblyai-node-sdk) · [官网](https://www.assemblyai.com) · 组织维护

**AssemblyAI 语音转写 API 的 JavaScript SDK**

为 Node.js/TypeScript 开发者提供的 AssemblyAI API 接口库，覆盖异步与流式语音转写、说话人分离、字幕（SRT/VTT）生成、词级时间戳，以及同步单连接转写（sync.transcribe/openLive/transcribeLive，支持边录边传）。需 AssemblyAI API key 调用云端服务。README 还包含面向 AI 编码助手的 CLAUDE.md、文档 MCP 服务器与技能安装方式，便于在 Claude Code/Cursor 等工具中获得最新 API 上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 异步/流式/同步转写，支持本地文件、URL、流、Buffer 输入
- 说话人分离、词级时间戳、SRT/VTT 字幕等语音理解能力
- openLive()/transcribeLive() 边录边传，重叠上传与录制
- 提供 CLAUDE.md、docs MCP 服务器与 npx skills 安装，供编码代理使用

## 适用场景

- 在 Node 应用中接入 AssemblyAI 做音频/视频转写
- 为电话、WebRTC 等实时音频流做实时转写
- 从转写文本生成字幕文件

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: The AssemblyAI JavaScript SDK provides an easy-to-use interface for interacting with the AssemblyAI API,
> L57: npm install assemblyai

## 星数曲线

```mermaid
xychart-beta
    title "AssemblyAI/assemblyai-node-sdk 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-11-30 77 → 2026-12-29 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d4621663429e` · [字段定义](../../DATASET.md)*
