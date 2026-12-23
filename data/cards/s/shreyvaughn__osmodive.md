# shreyvaughn/osmodive

⭐ 95 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/shreyvaughn/osmodive) · [官网](https://dive.osmosync.com) · 个人维护

**macOS 语音控制的电脑操作 Agent，免费开源替代 Skydive**

OsmoDive 是面向 macOS 的语音控制 computer-use agent：按住快捷键（默认右 Option）或免提模式下说出指令，AI 代为点击、输入、滚动。通过 macOS Accessibility 读取控件名称执行操作，需要图像时按需请求截图。简单指令不经 AI 调用直接执行。后端可选 Claude Code、Codex CLI（ChatGPT plan）、本地模型（Ollama/LM Studio）或任意 OpenAI chat 格式的 API 服务器。默认开启危险步骤确认，密码字段与未指定的网址被代码规则拦截。自述为早期版本，Windows 版本刚起步。源码安装，需 Xcode 与 Swift 6.2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音指令驱动 macOS 点击/输入/滚动，支持免提与唤醒词过滤
- 四种 AI 后端：Claude plan、ChatGPT plan、本地模型（Ollama/LM Studio）、OpenAI 格式 API key
- 经 macOS Accessibility 读取控件名称，图像仅在需要时获取（最多 8 张）
- 两档安全模式：默认危险步骤（发送/删除/支付）需确认

## 适用场景

- 用语音操作 Mac 上的应用完成日常任务
- 免提模式下连续口述多步操作
- 用本地模型实现全程不出机的语音控制

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Talk to your Mac and AI clicks, types and scrolls for you.** OsmoDive is a voice-controlled computer-use agent for
> L17: - **Your choice of AI:** a Claude plan, a ChatGPT plan, a local model, or an API key.
> L50: ## Choose your AI

## 星数曲线

```mermaid
xychart-beta
    title "shreyvaughn/osmodive 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 13 --> 102
    line [20, 46, 73, 95]
```

2026-12-20 20 → 2026-12-23 95（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1b4bedea0bc4` · [字段定义](../../DATASET.md)*
