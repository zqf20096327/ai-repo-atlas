# kareem-g/swoop

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/kareem-g/swoop) · 个人维护

**Linux 桌面语音+屏幕 agent：说话即可让模型操作电脑**

面向 Linux 桌面（含 macOS 移植）的语音+屏幕 agent：用户语音或文字输入指令，模型持续读取屏幕帧，流式返回逐行命令并由 Swoop 在安全门控下执行，dry-run 为默认模式，Drive（真实指针/键盘）需单独开启。模型以 vendor:model 形式接入，使用薄 HTTP 客户端而非厂商 SDK，支持本地与远程多类后端，并提供 `swoop doctor` 自检、按发行版给出系统依赖安装命令。无遥测，密钥来自环境变量或系统 keyring。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音/文字输入+连续屏幕感知，逐行流式执行命令
- 三种模式：Dry-run / Background（AT-SPI 应用内操作）/ Drive（需 opt-in）
- 多 vendor 接入：openai、anthropic、gemini、ollama、lmstudio、vllm、openai-compatible 等
- 支持通过 Claude Code CLI 用 Claude 登录态接入，免 API key

## 适用场景

- 对话式让 AI 帮我在桌面应用里完成操作
- 在 dry-run 下先查看计划命令再决定是否真实执行
- 用本地模型（ollama/lmstudio/vllm）离线驱动桌面 agent

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L18: Swoop is a Linux desktop voice+screen agent (with a macOS port,
> L20: watches the screen, a planner model streams back one command per line,
> L174: Address models as `vendor:model`. No vendor SDKs — thin HTTP clients,

## 星数曲线

```mermaid
xychart-beta
    title "kareem-g/swoop 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c95b96b51ce0` · [字段定义](../../DATASET.md)*
