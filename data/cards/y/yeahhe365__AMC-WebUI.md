# yeahhe365/AMC-WebUI

⭐ 928 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/yeahhe365/AMC-WebUI) · [官网](https://all-model-chat.pages.dev/) · 个人维护 · 中文 README

**面向 Gemini 用户的本地优先多模态 AI 聊天 WebUI**

基于 React 18 + Vite 的 All-in-one Model Console WebUI，主打 Gemini 原生能力：深度推理思维链可视化、Live API 实时音视频、图片生成、TTS、语音转录、深度搜索、Pyodide 浏览器端 Python 沙箱、MCP 工具桥接与授权机制。聊天数据默认存于浏览器 IndexedDB，支持 BYOK 或服务端托管密钥三种部署形态（Vite 静态、Docker 双容器、Pages+独立 API）。OpenAI 兼容模式仅覆盖标准聊天，不走 Gemini 专属工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Gemini 原生能力：Thinking、Live API、图片生成、TTS、语音转录、深度搜索
- 浏览器端 Pyodide Python 沙箱，按需加载 numpy/pandas 等科学计算包
- MCP 协议支持 stdio/SSE/Streamable HTTP，工具调用默认弹窗授权
- Local-First：数据存 IndexedDB，PWA 可安装并离线打开应用 Shell

## 适用场景

- 在浏览器中与 Gemini 进行多模态聊天和语音通话
- 自托管一个 BYOK 或服务端托管密钥的 Gemini 前端
- 通过 MCP 接入自有工具并控制调用授权
- 在浏览器沙箱中运行 Python 分析对话中的数据

## 场景标签

`聊天机器人` `图像生成` `语音合成` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L33: **AMC WebUI** 是一款基于 React 18 的 All-in-one Model Console WebUI，主打 Google Gemini 原生能力，并提供额外的 **OpenAI 兼容标准聊天模式**。项目坚持
> L49: - 项目的主能力路径，适用于 Thinking、Live API、Gemini Files API、Deep Search、Google Search、代码执行、图片生成等 Gemini 专属能力
> L95: - **深度搜索**：聚合 Google Search，自动规划搜索任务并提供精准引用

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/AMC-WebUI 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 926 --> 934
    line [930, 932, 929, 930, 933, 932, 931, 932, 931, 928, 927, 928, 928]
```

2026-11-02 930 → 2026-12-05 928（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `34b10abac554` · [字段定义](../../DATASET.md)*
