# kwami-labs/kwami

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/kwami-labs/kwami) · [官网](https://kwami.io) · 个人维护

**浏览器端 3D AI 伴侣 TypeScript 库，含语音与化身**

Kwami 是一个运行在浏览器的 TypeScript ESM 库，用于构建 3D AI 伴侣：在页面放置 canvas 即可渲染 WebGL 化身（blob、black hole、particles 等），并通过 LiveKit 语音管线接入 STT/LLM/TTS 或 realtime 供应商。每个实例包含化身、代理、人格（Soul）、长期记忆（Zep 适配器）、MCP 工具与页内 Skills 六个部分。化身本地渲染无需后端；语音、记忆与工具调度需自建 LiveKit agent 与令牌端点，库本身不托管，且要求 API key 保留在服务端。安装通过 pnpm/npm，`three` 为 peer 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WebGL 化身支持 blob-xyz、black-hole、particles-face、eye-iris、jarvis 五种渲染器与音频驱动形变
- 语音管线经 LiveKit 调度，可混合搭配 STT/LLM/TTS 或 realtime 供应商
- 支持 Soul 人格预设、Zep 长期记忆适配器与 MCP 工具接入
- blob 形变在 Web Worker 中运行，主线程不被阻塞

## 适用场景

- 在网页中嵌入一个能说话、倾听并记住用户的 3D 伴侣
- 为语音助手产品配置可实时更新的人格与情绪特质
- 通过 MCP 让网页化身代理调用外部工具能力

## 场景标签

`语音 Agent` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L48: **Kwami** is a browser TypeScript library for 3D AI companions. Drop a canvas on the page, give the companion a sou
> L63: |**Agent**|Voice pipeline over LiveKit — STT, LLM, TTS, or realtime|
> L71: The avatar is local: `new Kwami(canvas)` draws immediately. Voice, memory, and tool dispatch need a LiveKit-backed 

## 星数曲线

```mermaid
xychart-beta
    title "kwami-labs/kwami 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-08", "2026-12-01"]
    y-axis "stars" 48 --> 51
    line [50, 49, 50, 50]
```

2026-10-29 50 → 2026-12-01 50（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `def44e6fd81d` · [字段定义](../../DATASET.md)*
