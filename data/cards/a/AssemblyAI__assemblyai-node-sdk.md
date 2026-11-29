# AssemblyAI/assemblyai-node-sdk

⭐ 77 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/AssemblyAI/assemblyai-node-sdk) · [官网](https://www.assemblyai.com) · 组织维护

**给 Node.js 开发者的 AssemblyAI 语音转写 API SDK**

TypeScript 编写的 AssemblyAI API 客户端 SDK，主要面向 Node.js，同时兼容其他运行时与浏览器 CDN 加载。封装异步转写、同步转写、流式转写、说话人分离、字幕生成（SRT/VTT）等接口，支持本地文件、URL、流、Buffer 多种音频输入，并提供任务提交/轮询、连接预热、实时上传等机制。使用需 AssemblyAI 账号与 API key。仓库附带 CLAUDE.md 与 MCP 文档服务接入说明，辅助 AI 编码代理获取最新 API 上下文。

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

- 封装异步与流式语音转写、说话人分离、字幕生成等 API
- 音频输入支持 URL、本地文件、流与 Buffer
- 同步转写提供连接预热与录音中实时上传机制
- 内置 CLAUDE.md 并提供 docs MCP 服务器接入

## 适用场景

- 在 Node.js 应用中给音视频文件生成文字稿
- 给麦克风或电话流做实时语音转写
- 从转写结果生成 SRT/VTT 字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: The AssemblyAI JavaScript SDK provides an easy-to-use interface for interacting with the AssemblyAI API,
> L13: It is written primarily for Node.js in TypeScript with all types exported, but also compatible with other runtimes.

## 星数曲线

```mermaid
xychart-beta
    title "AssemblyAI/assemblyai-node-sdk 星数(近 2 点)"
    x-axis ["2026-10-27", "2026-11-29"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-10-27 77 → 2026-11-29 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b864fa1b8382` · [字段定义](../../DATASET.md)*
