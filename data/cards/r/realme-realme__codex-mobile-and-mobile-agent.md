# realme-realme/codex-mobile-and-mobile-agent

⭐ 3 · Dart · AGPL-3.0 · 推送 2026-11-04 · [GitHub](https://github.com/realme-realme/codex-mobile-and-mobile-agent) · [官网](https://github.com/realme-realme/codex-mobile#readme) · 组织维护 · 中文 README

**Android 手机端 Agent 应用：让 GPT 操控手机与执行任务**

基于 Flutter/Dart 与 Kotlin 构建的独立社区 Android 应用，将模型对话、手机操控、文件工作区和终端整合在原生界面中。用户配置服务地址、API Key 与模型后，Agent 可在授权下读取屏幕、点击、输入并执行操作，敏感步骤通过确认框由用户决定；支持查看流式回答、工具调用与历史会话。提供 ARM64 APK 直接安装，兼容 Android 8.0+；本机运行环境不等于模型离线运行，模型费用由所选服务商收取。README 明确这不是 OpenAI 官方客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 授权后读取屏幕、点击、输入的手机端 Agent，敏感步骤需确认框授权
- 可配置服务地址、API Key 与模型，引擎支持时可使用订阅授权
- 文件工作区与终端：阅读文件、处理数据、运行命令
- Release 提供 ARM64 APK 直接下载，无需编译源码

## 适用场景

- 在手机上通过对话让 Agent 读取工作区文件并整理输出
- 授权 Agent 代为执行手机上的点击与输入操作
- 连接远程主机让 Agent 运行命令并交付结果

## 场景标签

`GUI 自动化` `编码 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L14: 把想做的事说出来，在手机上查看 Agent 的回答、工具调用与执行结果。Codex Mobile 把模型对话、手机操控、文件工作区和终端放进一个简洁的原生 Android 界面。
> L22: |**GPT / 兼容模型接入**|配置服务地址、API Key 和模型；引擎支持时可使用订阅授权。工具能力取决于模型与服务。|
> L23: |**手机端 Agent**|授权后读取屏幕、点击、输入和执行操作；敏感步骤通过手机确认框由你决定。|

## 星数曲线

```mermaid
xychart-beta
    title "realme-realme/codex-mobile-and-mobile-agent 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `94b4b6ac780e` · [字段定义](../../DATASET.md)*
