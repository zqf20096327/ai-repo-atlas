# AssemblyAI/assemblyai-node-sdk

⭐ 77 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/AssemblyAI/assemblyai-node-sdk) · [官网](https://www.assemblyai.com) · 组织维护

**Node.js 开发者调用 AssemblyAI 转写与音频理解 API 的官方 SDK**

AssemblyAI 官方 JavaScript SDK，以 TypeScript 编写并导出全部类型，主要面向 Node.js，也兼容其他运行时与 CDN 加载。提供音频/视频文件转写（远程 URL、本地文件、流、buffer）、同步与流式/实时转写接口（transcribe/submit/openLive/transcribeLive）、说话人分离等 Speech Understanding 选项、句子/段落/字幕（SRT/VTT）提取与转写管理。README 还给出与 Claude Code、Cursor、Copilot 等编码代理配合的 CLAUDE.md 上下文、docs MCP 服务器与 skill 安装方式。使用需 AssemblyAI API key。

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

- 支持异步、同步与流式/实时语音转写（transcripts/sync/streaming 接口）
- 提供说话人分离等 Speech Understanding 模型选项与语言检测
- 支持 SRT/VTT 字幕生成、词级时间戳与转写分页管理
- 提供 CLAUDE.md 上下文文件、docs MCP 服务器与 agent skill 供编码代理使用

## 适用场景

- 在 Node.js 应用中把音频或视频文件转成文字稿
- 为直播/通话等实时音频流做实时转写
- 生成 SRT/VTT 字幕或做说话人分离分析

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: The AssemblyAI JavaScript SDK provides an easy-to-use interface for interacting with the AssemblyAI API,
> L57: npm install assemblyai

## 星数曲线

```mermaid
xychart-beta
    title "AssemblyAI/assemblyai-node-sdk 星数(近 2 点)"
    x-axis ["2026-11-18", "2026-12-17"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-11-18 77 → 2026-12-17 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `70bfe5065c46` · [字段定义](../../DATASET.md)*
