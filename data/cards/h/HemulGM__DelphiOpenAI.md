# HemulGM/DelphiOpenAI

⭐ 319 · Pascal · MIT · 推送 2026-11-29 · [GitHub](https://github.com/HemulGM/DelphiOpenAI) · 个人维护

**Delphi 开发者接入 OpenAI 及兼容 API 的非官方客户端库**

面向 Delphi 开发者的 OpenAI 公共 API 客户端库，声明为非官方（OpenAI 官方不提供 Delphi SDK）。封装 Chat、Completion、Images、Vision、Function Calling、流式（SSE/WebSocket）、工具调用链、分页、重试与取消等接口；兼容 Azure OpenAI、DeepSeek、YandexGPT、Qwen、GigaChat 等 OpenAI 兼容 API。通过 GetIt 安装或将源码路径加入 IDE。默认聊天模型为 gpt-6-luna，旧版路由（Assistants/Edits/Engines 等）仅作兼容保留。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 Chat、Completions、Images、Vision、Function Calling 等接口
- 支持 SSE 流式与 WebSocket（Realtime/Live）连接
- 兼容 Azure OpenAI、DeepSeek、YandexGPT、Qwen、GigaChat 等 OpenAI 兼容 API
- 提供 GetIt 包安装与源码路径两种接入方式

## 适用场景

- 在 Delphi 桌面/服务端应用中调用 ChatGPT 类对话模型
- 在 Delphi 程序中生成图像或处理语音识别 API
- 用流式接口为 Delphi 应用实现打字机式输出

## 场景标签

 · 领域:开发工具/LLM API 客户端

## 证据(README 行号)

> L10: This repository contains a Delphi client for the OpenAI public API.
> L15: Also, the library is compatible with the following AI APIs (tested):
> L36: You can install the package from `GetIt` directly in the IDE. Or, to use the library, just add the `root` folder to

## 星数曲线

```mermaid
xychart-beta
    title "HemulGM/DelphiOpenAI 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 315 --> 321
    line [317, 316, 319, 320, 319, 320, 319, 320, 319, 319]
```

2026-11-02 317 → 2026-12-05 319（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `8dbdba677807` · [字段定义](../../DATASET.md)*
