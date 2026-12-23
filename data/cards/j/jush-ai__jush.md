# jush-ai/jush

⭐ 34 · Rust · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/jush-ai/jush) · [官网](https://jush.ai) · 组织维护

**自托管网页 AI agent：多设备共用同一对话与执行环境**

Jush 是部署在自己服务器上的网页 AI agent，服务器集中保存所有对话，任务通过各设备上的 runner 执行，可运行于云沙箱或用户的 macOS/Windows/Linux 机器，关闭浏览器后任务继续运行并通知。架构为 Rust 编写的服务器、runner 与 shell 工具，网页端用 Vue/TypeScript。agent 以 shell 为核心工具，浏览器、其他机器与子 agent 均为 shell 命令，可管道组合；支持多 agent 并行、定时唤醒与多用户隔离。使用模型需在设置中自行添加 Provider。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 以 bash 兼容 shell（Rust 实现）作为 agent 唯一核心工具，命令可管道组合
- 任务后台持续运行，关闭标签页后仍执行并通知
- 多设备接入：浏览器、云沙箱、macOS/Windows/Linux 机器，支持 NAT 后外连
- 多 agent 并行分工、cron 定时唤醒与多用户各自沙箱

## 适用场景

- 在手机和电脑间延续同一个 agent 对话与任务
- 让 agent 操作多台机器，如 Mac 构建、Windows 测试
- 家庭服务器（Homelab）上自托管日常 AI 助手
- 通过浏览器让 agent 驱动 Chrome 做网页与文档调研

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Jush is a web-based AI agent you host on your own server. Open it in any
> L87: - **Any API**: Anthropic, OpenAI, Gemini, coding plans such as Kimi, GLM or MiniMax, and local models.
> L94: Jush doesn't wrap Claude Code or Codex: its own runtime drives every model.

## 星数曲线

```mermaid
xychart-beta
    title "jush-ai/jush 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-24 32 → 2026-12-23 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `407ff1d1478e` · [字段定义](../../DATASET.md)*
