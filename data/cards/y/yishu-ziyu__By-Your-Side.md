# yishu-ziyu/By-Your-Side

⭐ 13 · TypeScript · 推送 2026-12-27 · [GitHub](https://github.com/yishu-ziyu/By-Your-Side) · 个人维护 · 中文 README

**Chrome 侧边栏 AI agent：读网页并代你在登录浏览器中执行多步操作**

以 Chrome Manifest V3 扩展形式运行，无配套云端后端，本地执行 agent 循环。功能包括跨活动/后台标签页、PDF、视频字幕的问答（数字高亮并映射回页面原文）、页边批注卡与双语翻译、表单填写与多步网页操作（提交前可一键撤销）、沙箱内图表与迷你工具生成、语音对话。模型连接由用户自带账号或 API key 直连，无中间服务器；写入操作需确认，支付按钮被硬性阻止。需桌面 Chrome 120+，可从商店安装或从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨标签页/PDF/视频字幕的溯源问答，数字高亮并联动页面原文
- 多步网页操作附执行回执与提交前一键撤销
- 直连多提供商（OAuth 或 API key、自定义 OpenAI 兼容端点），无中间服务器
- 读写分离门控：发送/POST 需确认，支付按钮拒绝点击

## 适用场景

- 让 agent 帮我填表但在提交前停下供我检查
- 阅读长文档/网页时直接提问并核对文中数字
- 对网页内容做批注、事实核查和双语翻译
- 用语音同时提问和下达多标签页任务

## 场景标签

`浏览器自动化` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L3: **An AI agent that works alongside you in Chrome.**
> L37: - **API keys**: Anthropic, OpenAI, Google Gemini, DeepSeek, OpenDesign, StepFun, OpenRouter, Moonshot AI, MiniMax, 

## 星数曲线

```mermaid
xychart-beta
    title "yishu-ziyu/By-Your-Side 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-16", "2026-12-17", "2026-12-27", "2026-12-29"]
    y-axis "stars" 10 --> 15
    line [11, 12, 14, 13, 13]
```

2026-12-09 11 → 2026-12-29 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `744b653f7790` · [字段定义](../../DATASET.md)*
