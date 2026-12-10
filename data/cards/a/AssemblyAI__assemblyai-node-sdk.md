# AssemblyAI/assemblyai-node-sdk

⭐ 77 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/AssemblyAI/assemblyai-node-sdk) · [官网](https://www.assemblyai.com) · 组织维护

**AssemblyAI API 的 JavaScript SDK：语音转写与音频智能接入**

为 Node.js/TypeScript 开发者提供的 AssemblyAI API 客户端 SDK，支持异步与流式转写、文本转语音及 Speech Understanding 模型（如说话人分离），提供 transcribe/submit 轮询、waitUntilReady、句子/段落/SRT/VTT 字幕导出、transcript 分页管理等接口；另提供 client.sync 单连接同步转写与 openLive()/transcribeLive() 边录边传模式。通过 npm/yarn/pnpm/bun 安装，也支持 UNPKG CDN 以 script 标签加载。需 AssemblyAI API key。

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

- 异步转写与流式转写、文本转语音接口
- client.sync 单连接同步转写与 openLive/transcribeLive 边录边传
- 字幕导出（SRT/VTT）、说话人分离等 Speech Understanding 选项
- 提供 CLAUDE.md、docs MCP server 与 agent skill 供 AI 编码助手使用

## 适用场景

- 在 Node.js 应用中接入语音转文字功能
- 对音视频文件生成字幕或做说话人分离分析
- 在录制过程中流式上传音频以降低整体延迟

## 场景标签

`语音识别` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L11: The AssemblyAI JavaScript SDK provides an easy-to-use interface for interacting with the AssemblyAI API,
> L57: npm install assemblyai

## 星数曲线

```mermaid
xychart-beta
    title "AssemblyAI/assemblyai-node-sdk 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-11-11 77 → 2026-12-10 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e1d9fef15f8a` · [字段定义](../../DATASET.md)*
