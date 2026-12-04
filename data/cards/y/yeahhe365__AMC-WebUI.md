# yeahhe365/AMC-WebUI

⭐ 928 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/yeahhe365/AMC-WebUI) · [官网](https://all-model-chat.pages.dev/) · 个人维护 · 中文 README

**基于 Gemini 的本地优先多模态 AI 聊天 WebUI 控制台**

基于 React 18 + Vite 的 All-in-one Model Console WebUI，以 Gemini 原生能力为主路径，同时提供 OpenAI 兼容聊天模式（独立 Key/Base URL/模型列表）。Local-First：聊天数据存于浏览器 IndexedDB；支持标准 Vite 构建、Docker 双容器（web+api）与静态前端加独立 Node API 三种部署形态。功能覆盖思维链可视化、Live API 实时音视频、深度搜索、Pyodide 浏览器端 Python 沙箱、MCP 工具桥接（含弹窗授权）、多 Key 轮询与七种界面语言。部署文档声明代理方案定位为受信任自托管环境，不建议直接作为公网多用户网关。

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

- Gemini 原生与 OpenAI 兼容双 API 路径，双 Key 配置隔离
- MCP 桥接支持 stdio/SSE/Streamable HTTP，工具调用默认弹窗授权
- 浏览器端 Pyodide Python 沙箱，按需加载 numpy/pandas 等包
- Live API 双向实时音视频与屏幕共享，WebSocket 全代理

## 适用场景

- 搭建自托管的 Gemini 多模态聊天界面
- 在浏览器里跑 Python 沙箱做代码执行和绘图
- 通过 MCP 接入自己的工具服务
- 用 OpenAI 兼容模式接入 DeepSeek、Kimi 等其他服务商

## 场景标签

`聊天机器人` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L33: **AMC WebUI** 是一款基于 React 18 的 All-in-one Model Console WebUI，主打 Google Gemini 原生能力，并提供额外的 **OpenAI 兼容标准聊天模式**。项目坚持
> L49: - 项目的主能力路径，适用于 Thinking、Live API、Gemini Files API、Deep Search、Google Search、代码执行、图片生成等 Gemini 专属能力

## 星数曲线

```mermaid
xychart-beta
    title "yeahhe365/AMC-WebUI 星数(近 13 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 926 --> 934
    line [930, 932, 929, 930, 933, 932, 931, 932, 931, 928, 927, 928, 928]
```

2026-11-01 930 → 2026-12-04 928（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d55c4aea6229` · [字段定义](../../DATASET.md)*
