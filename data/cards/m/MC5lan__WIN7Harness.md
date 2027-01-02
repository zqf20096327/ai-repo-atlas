# MC5lan/WIN7Harness

⭐ 23 · Go · MIT · 推送 2026-12-26 · [GitHub](https://github.com/MC5lan/WIN7Harness) · [官网](https://mc5lan.github.io/) · 个人维护 · 中文 README

**面向 Windows 7 SP1 用户的本地 AI 编程智能体桌面应用**

以单一 Go 静态二进制承载 Agent 状态机、工具调用与会话管理，界面使用随包分发的 WebView2 Fixed 109，无需安装 Evergreen、.NET 或 Electron。面向仍在使用 Windows 7 SP1 的开发者：通过设置页填写 OpenAI 兼容端点、API Key 与模型 ID 即可开始对话，提供文件读写、命令执行、Git、LSP、MCP、插件市场、办公文档生成等能力。限制：Win7 与 Go 1.20 已无上游安全更新，原生 32 位 Win7 不在验证基线内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态 Go 核心，无 .NET/Electron/系统运行时依赖，提供 x64 与 x86 安装包
- 支持 OpenAI Chat Completions/Responses、Anthropic Messages、Google Gemini 协议及工具调用
- 插件市场托管于独立仓库，支持签名索引、WASM 沙箱与能力授权
- 内置截图/鼠标/UIA 桌面控制与 WebView2/CDP 浏览器核心

## 适用场景

- 在无法升级的 Win7 旧机器上使用 AI 编程助手
- 通过对话对代码目录执行文件编辑、Git 与测试操作
- 配置本地 Ollama 端点进行离线/本机推理
- 用语音插件或手机远程指挥台控制会话任务

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: WIN7 Harness 把现代 AI 编程智能体带到 **Windows 7 SP1**。单一 Go 静态核心承载 Agent、工具与会话，界面使用随包分发的 WebView2 Fixed 109，无需安装系统 Evergree
> L59: - **多协议模型** — OpenAI Chat Completions / Responses、Anthropic Messages、Google Gemini；流式、工具调用、思考强度、提示缓存、模型发现与自动降级。
> L60: - **编程智能体** — 文件读写与搜索、命令执行、测试、Git、LSP、代码索引、补丁审阅、MCP、子代理、技能包、并行任务与后台目标循环。

## 星数曲线

```mermaid
xychart-beta
    title "MC5lan/WIN7Harness 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 24
    line [7, 8, 9, 10, 12, 14, 15, 16, 19, 20, 21, 23, 23]
```

2026-12-04 7 → 2027-01-02 23（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `fa3d2e72d629` · [字段定义](../../DATASET.md)*
