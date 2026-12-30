# danielmiessler/Fabric

⭐ 45,047 · Go · MIT · 推送 2026-12-29 · [GitHub](https://github.com/danielmiessler/Fabric) · [官网](https://danielmiessler.com/p/fabric-origin-story) · 个人维护

**用众包提示词组织 AI 能力的命令行框架**

开源框架，将 AI 提示词（Patterns）按现实任务组织，供用户在不同工具中收集、管理与复用；命令行为主要界面，另提供 REST API、终端 UI 与 Web 界面。用户输入文本/YouTube 链接/PDF 等内容，经选定 pattern 调用后端模型获得摘要、改写、评分等输出。支持数十家模型提供商与 OpenAI 兼容后端、多种独立 web 搜索开关、10 种语言本地化，通过安装脚本、二进制包、go install 与 Docker 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 100,252 位贡献者
- 涨星:近 1 天 **+28**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 76,472(100 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 按任务组织的众包提示词库（Patterns），支持版本管理与自定义 pattern
- CLI/REST API/终端 UI/Web 多种界面，输出可流式展示
- 支持 OpenAI、Anthropic、Ollama、llama.cpp 等大量提供商与本地运行时
- 提供 13 个独立 web 搜索开关与 YouTube 转录/播放列表处理

## 适用场景

- 在命令行中对任意文本套用 pattern 生成摘要或改写
- 提取 YouTube 视频和播客中最有意思的片段
- 把自己的常用提示词集中管理并在各工具间复用
- 总结晦涩的学术论文

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L22:  <code>fabric</code> is an open-source framework for augmenting humans using AI.
> L50: **Fabric was created to address this by creating and organizing the fundamental units of AI—the prompts themselves!
> L52: Fabric organizes prompts by real-world task, allowing people to create, collect, and organize their most important 

## 星数曲线

```mermaid
xychart-beta
    title "danielmiessler/Fabric 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 44783 --> 45071
    line [44807, 44816, 44825, 44841, 44856, 44861, 44870, 44876, 44892, 44898, 44905, 44915, 44931, 44941, 44945, 44964, 44968, 44972, 44991, 45000, 45009, 45013, 45017, 45025, 45027, 45033, 45047]
```

2026-12-01 44,807 → 2026-12-30 45,047（+240）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `651e32fe17d1` · [字段定义](../../DATASET.md)*
