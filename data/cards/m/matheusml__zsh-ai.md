# matheusml/zsh-ai

⭐ 235 · Shell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/matheusml/zsh-ai) · 个人维护

**zsh 插件：自然语言即时生成 shell 命令**

一个 zsh 插件，用户输入以 # 开头的自然语言描述后，插件生成对应 shell 命令供用户检查、编辑并再次回车执行，也可直接以 zsh-ai "..." 方式调用。请求上下文包含目录路径、邻近文件名、项目类型、git 分支/状态与操作系统信息。支持托管服务商 API key、复用 T3 Code 的 Claude 登录，或通过 Ollama/Apfel 使用本地模型（Apfel 使用支持的 Mac 上的设备端模型）。安装依赖 zsh 5.0+、curl、perl，jq 可选，提供 brew 安装及 Oh My Zsh/Antigen/手动安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入 # 加自然语言描述即生成 shell 命令，可编辑后再执行
- 请求携带目录路径、文件名、项目类型、git 状态与 OS 上下文
- 支持托管模型、复用 T3 Code Claude 登录，或 Ollama/Apfel 本地模型
- 支持 ZSH_AI_PROMPT_EXTEND 自定义命令偏好与触发符配置

## 适用场景

- 忘了命令语法时用自然语言生成 shell 命令
- 根据当前 git 上下文生成版本控制操作命令
- 在无 API key 环境下用本地模型生成命令

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Type `# ` and describe a command. Press Enter to get it at your prompt.
> L23: branch/status, and OS. Choose a hosted provider, or run a local model with

## 星数曲线

```mermaid
xychart-beta
    title "matheusml/zsh-ai 星数(近 7 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 227 --> 234
    line [228, 229, 230, 231, 232, 233, 233]
```

2026-11-08 228 → 2026-12-08 233（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5d95ee7cbc34` · [字段定义](../../DATASET.md)*
