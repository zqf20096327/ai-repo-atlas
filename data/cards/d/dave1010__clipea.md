# dave1010/clipea

⭐ 307 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/dave1010/clipea) · 个人维护

**命令行 AI 助手：自然语言生成 shell 命令并执行**

Clipea 是一个 Python 编写的命令行工具，用户用自然语言描述任务后由 LLM 生成 shell 命令，确认后运行。支持通过 pipx 安装，默认使用 OpenAI GPT-3.5，也可配置为 llm 库支持的其它模型（如 Llama）。提供 Zsh 集成：将生成的命令放入输入缓冲区，可编辑后执行；自动获取 OS、shell 等有限环境信息以改进响应；stdin 传入数据上限 8192 字节；支持自定义系统提示词；无对话上下文记忆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言生成 shell 命令，确认后才运行
- Zsh 集成：命令写入输入缓冲区，可编辑并计入 shell 历史
- stdin 数据管道输入（上限 8192 字节）
- 自定义系统提示词与可配置 LLM 后端（基于 llm 库）

## 适用场景

- 用自然语言快速生成文件操作、系统管理等 shell 命令
- 在 zsh 中用 ?? 别名把任务转成可编辑的待执行命令
- 通过 stdin 让 LLM 解释命令输出或项目结构

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: Clipea is a streamlined, cheap and hackable tool that integrates GPT with your console.
> L13: Tell Clipea what you want to do and it'll give you a shell command, asking you if you want to run it. Clipea works 
> L196: By default it will use OpenAI's GPT-3.5 model but can be configured to other models, such as Llama.

## 星数曲线

```mermaid
xychart-beta
    title "dave1010/clipea 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-19"]
    y-axis "stars" 306 --> 308
    line [307, 307]
```

2026-12-14 307 → 2026-12-19 307（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `2d1f8550161a` · [字段定义](../../DATASET.md)*
