# Parvez2017/lunatap

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Parvez2017/lunatap) · [官网](https://parvez2017.github.io/lunatap/) · 组织维护

**让 AI 编码代理在模拟器/真机上构建并测试 iOS 应用的 MCP 服务器**

Lunatap 是一个开源 MCP 服务器，接入 Claude Code、Cursor 等编码代理：代理可构建 Xcode 工程、在 iOS 模拟器或真机上执行点击/输入/断言等操作，并回传每步的日志与 HTTP 流量作为证据。提供 mobile_build/observe/act/logs/net/flow/walkthrough 等工具，flow 可在 CI 重放并在多模拟器并行运行。基于可访问性树与设备端文字识别定位元素。要求 macOS + Xcode 15+、Python 3.12+，安装脚本自动构建 WebDriverAgent 并注册到 IDE。源自 Google 的 Artemis 分叉。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 工具集：构建、观察、点击/输入/断言、日志与 mitmproxy 网络证据逐步对齐
- 记录的 flow 可在 CI 重放并同时在多个模拟器运行，首步失败即退出
- 会话可生成带字幕的走查 MP4，每步截图并保留 trace
- 内置自主代理可接收自然语言目标，由 Gemini/OpenAI/Ollama 等模型驱动

## 适用场景

- 让 IDE 里的编码代理自己构建应用并验证界面改动
- 复现 bug 时带上逐步日志和网络请求证据
- 把记录的操作路径作为 CI 冒烟测试重放

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Let your AI agent test your iOS app.
> L13:  MCP server
> L285:      harness tools: your agent steers               autonomous agent: Lunatap steers

## 星数曲线

```mermaid
xychart-beta
    title "Parvez2017/lunatap 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0e7b1d61df7c` · [字段定义](../../DATASET.md)*
