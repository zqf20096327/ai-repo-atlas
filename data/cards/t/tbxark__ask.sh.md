# tbxark/ask.sh

⭐ 34 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/tbxark/ask.sh) · [官网](https://www.npmjs.com/package/ask.sh) · 个人维护

**纯 bash 终端脚本：在命令行直接向 LLM 提问**

一个用 bash 编写的终端工具，用户可在终端直接向 LLM 提问、把命令输出作为上下文让 AI 解答、生成不熟悉的 shell 命令。通过 OpenAI 兼容 API 接入各 LLM 服务，支持配置文件与环境变量两种配置方式，提供插件机制（gen_content/after_ask 两个函数接口）扩展用途，如翻译插件。仅依赖 curl 和 jq，无 nodejs 依赖（作者因原项目 shell-ask 依赖 nodejs 而用 bash 重写）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 bash 实现，仅依赖 curl 和 jq
- 支持所有 OpenAI 兼容 LLM API，可自定义端点与模型
- 命令输出可作管道上下文传给 AI 解答
- 插件机制可自定义上下文生成与结果处理

## 适用场景

- 在终端快速提问 LLM 而不切换窗口
- 把命令输出管道给 AI 解释（如本机 IP 查询）
- 生成不熟悉的 shell 命令
- 通过插件扩展如文本翻译等用途

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Ask LLM directly from your terminal, and let the AI answer your terminal's output without leaving the terminal. Or g
> L20: - All OpenAI Compatible LLMs API

## 星数曲线

```mermaid
xychart-beta
    title "tbxark/ask.sh 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-12"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-30 34 → 2026-12-12 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `55462fa1c80f` · [字段定义](../../DATASET.md)*
