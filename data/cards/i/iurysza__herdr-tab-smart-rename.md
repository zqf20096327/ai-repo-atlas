# iurysza/herdr-tab-smart-rename

⭐ 79 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/iurysza/herdr-tab-smart-rename) · 个人维护

**为 Herdr 终端标签页自动生成任务语义名称的插件**

面向 Herdr 终端的标签页命名插件：读取标签页中正在运行的任务上下文，生成 2–4 个 Title Case 英文单词（30 字符以内）的名称，已知进程走确定性标签，其余交给模型生成并在格式与归属校验后更新标签；手动命名的标签保持不变，模糊上下文时放弃命名。支持 Pi、OpenCode 或 Direct OpenAI 兼容 API 三种模型来源，Direct 可配置一次回退 provider，对常见密钥模式与 home 路径做尽力脱敏。macOS 提供原生服务安装脚本，另有 legacy daemon 与 Windows 安装路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取标签页任务上下文自动生成 2–4 词英文标签，模糊时放弃命名
- 三种模型来源：Pi、OpenCode、Direct OpenAI 兼容 API（含回退 provider）
- 本地与远程机器的标签页均可从单一安装点命名
- naming-prompt.md 可自定义命名指令，兼作运行时默认系统提示词

## 适用场景

- 在多个并行 agent 会话间快速分辨各标签页内容
- 为本地测试、开发服务器、远程 shell 等任务自动打标签
- 对包含敏感文本的标签页手动命名以保护内容

## 场景标签

 · 领域:开发者工具/终端

## 证据(README 行号)

> L5: Name Herdr tabs automatically from the task running inside them.
> L84: Smart Rename supports three model sources:
> L88: - **Direct**: calls an OpenAI-compatible API configured in `provider.env`, with built-in defaults for `openai` and 

## 星数曲线

```mermaid
xychart-beta
    title "iurysza/herdr-tab-smart-rename 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-10", "2026-12-24"]
    y-axis "stars" 76 --> 80
    line [77, 78, 79, 79]
```

2026-11-25 77 → 2026-12-24 79（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `633beca51337` · [字段定义](../../DATASET.md)*
