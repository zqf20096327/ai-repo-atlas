# iurysza/herdr-tab-smart-rename

⭐ 77 · TypeScript · 推送 2026-11-30 · [GitHub](https://github.com/iurysza/herdr-tab-smart-rename) · 个人维护

**Herdr 终端插件：按标签页内运行任务自动生成命名**

为 Herdr 终端应用提供标签页自动命名的插件/后台服务：读取标签页当前运行任务，由 Pi、OpenCode 或 Direct 方式调用的 OpenAI 兼容 API 生成 2–4 个词的英文短名；已知进程走确定性标签，模型命名在新 Pi 或 Claude Code 会话等待可读请求后触发，手动命名的标签保持不变，按 ctrl-shift-r 可显式重命名。每次请求发送不超过 4,500 字符的上下文并做密钥模式脱敏。macOS 提供原生服务安装脚本，另有旧版 daemon 插件与 Windows 安装路径，运行依赖 Bun 1.2.23+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种模型来源：Pi、OpenCode、Direct OpenAI 兼容 API，支持可选 fallback 提供方
- 已知进程用确定性标签，模型命名在新会话等待可读请求后再触发
- 4,500 字符上下文上限，尽力脱敏密钥模式与本地 home 路径
- 通过安装脚本注册 LaunchAgent 并注册 ctrl-shift-r 触发键

## 适用场景

- 在代码评审、失败测试、远程 shell 等多个标签页间快速分辨各标签内容
- 让远程机器上接入 core 的标签页也获得自动命名
- 在运行 agent 会话的终端里避免启动横幅产生噪音标签

## 场景标签

 · 领域:开发工具/终端

## 证据(README 行号)

> L5: Name Herdr tabs automatically from the task running inside them.
> L84: Smart Rename supports three model sources:
> L88: - **Direct**: calls an OpenAI-compatible API configured in `provider.env`, with built-in defaults for `openai` and 

## 星数曲线

```mermaid
xychart-beta
    title "iurysza/herdr-tab-smart-rename 星数(近 4 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-12-03"]
    y-axis "stars" 76 --> 79
    line [77, 78, 77, 77]
```

2026-10-31 77 → 2026-12-03 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f7a615fd8312` · [字段定义](../../DATASET.md)*
