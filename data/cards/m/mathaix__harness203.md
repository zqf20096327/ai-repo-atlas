# mathaix/harness203

⭐ 18 · JavaScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/mathaix/harness203) · [官网](https://claramap.com) · 组织维护

**基于 Pi 的开源 Chrome 扩展：对话式操作网页研究、摘要与提取**

以 Chrome 扩展形式打包的 AI agent，构建于 Pi 之上，分侧边栏聊天面板与页面助手两部分：面板持有 API key 并控制权限，页面助手读写页面但不持密钥、不发网络请求。用户通过聊天让模型逐步调用 find/click/type 等页面工具完成任务，支持录制 routine 重复任务、编写 skill 自定义行为、经 MCP 接入工具服务器，页面修改可撤销、表格可导出 CSV。全部本地运行，无账户、无服务器、无遥测。需 Chrome 与 Node.js，从源码以开发者模式加载，尚未上架 Chrome Web Store，作者标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 侧边栏/页面助手双组件架构：密钥与权限隔离于面板
- 页面级工具（find/click/type/scroll/复制表格）逐步执行，写操作先询问
- routine 录制重复任务、skill 自定义指令、MCP 工具服务器接入
- 本地运行：无账户、无服务器、无遥测，Ollama 时数据不出本机

## 适用场景

- 在商品页对话式汇总差评主题
- 隐藏广告并翻译页面选区内容
- 让 AI 去活动日历查找并列出周末活动
- 把常用操作录制成 routine 一键重放

## 场景标签

`浏览器自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Harness203 is a personal browser assistant that lets you interact with web pages as you browse.
> L20: Harness203 is an AI agent built on Pi, bundled directly into a Chrome extension that sits beside any open tab.
> L31: Each request, step by step. 1: you ask in the side panel, for example Summarize negative reviews. 2: the model pick

## 星数曲线

```mermaid
xychart-beta
    title "mathaix/harness203 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 4 --> 19
    line [5, 9, 11, 14, 15, 17, 18, 18]
```

2026-12-10 5 → 2026-12-19 18（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `0db9384abafa` · [字段定义](../../DATASET.md)*
