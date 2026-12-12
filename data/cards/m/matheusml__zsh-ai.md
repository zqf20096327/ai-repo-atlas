# matheusml/zsh-ai

⭐ 235 · Shell · MIT · 推送 2026-12-07 · [GitHub](https://github.com/matheusml/zsh-ai) · 个人维护

**zsh 插件：将自然语言描述转换为 shell 命令**

以 zsh 插件形式运行的命令生成工具：在提示符输入 `#` 开头的自然语言描述，回车后生成对应 shell 命令供用户查看、编辑后执行，也可直接以 `zsh-ai "..."` 方式调用。请求上下文包含目录路径、附近文件名、项目类型、git 分支/状态与操作系统信息。支持托管 provider 与本地模型（Ollama、LM Studio、Apfel），Apfel 在受支持的 Mac 上使用苹果端侧模型，无需 API key。安装依赖 zsh 5.0+、curl、perl，提供 Homebrew 安装及 Oh My Zsh、Antigen 等接入方式。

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

- `#` 注释触发式自然语言生成 shell 命令
- 请求附带上目录、文件名、项目类型、git 状态与 OS 上下文
- 支持本地模型 Ollama / LM Studio / Apfel，Apfel 走苹果端侧模型
- 可自定义命令偏好（ZSH_AI_PROMPT_EXTEND）与触发方式

## 适用场景

- 忘记命令语法时用自然语言描述并生成命令
- 让生成命令结合当前 git 状态与项目类型
- 在 Apple Silicon Mac 上用端侧模型本地生成命令

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Type `# ` and describe a command. Press Enter to get it at your prompt.
> L23: branch/status, and OS. Choose a hosted provider, or run a local model with

## 星数曲线

```mermaid
xychart-beta
    title "matheusml/zsh-ai 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-25", "2026-11-27", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12"]
    y-axis "stars" 228 --> 236
    line [229, 230, 231, 232, 233, 235, 235]
```

2026-11-13 229 → 2026-12-12 235（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `709e3cca7eb4` · [字段定义](../../DATASET.md)*
