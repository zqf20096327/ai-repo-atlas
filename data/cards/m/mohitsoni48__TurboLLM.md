# mohitsoni48/TurboLLM

⭐ 304 · TypeScript · 推送 2026-12-23 · [GitHub](https://github.com/mohitsoni48/TurboLLM) · [官网](https://turbollm.dev) · 个人维护

**本地 LLM 工作区：自托管模型跑聊天、编码 agent 与 API**

以 npm 包或桌面应用分发的本地推理工作区：一条命令启动本地 daemon，自动检测 GPU 并选择匹配的推理引擎（支持 llama.cpp、vLLM、MLX 等及社区 fork），在同一端口提供 Anthropic 与 OpenAI 兼容 API。功能覆盖流式聊天、读写仓库文件的编码 agent、自定义 agent（含 SKILL.md 技能与 MCP）、定时任务。离线优先，无账号与云端 key；仅推理，不支持训练/微调；默认开启匿名遥测，可用 --no-telemetry 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动检测 GPU 并为引擎调优启动参数，显示实测 tokens/sec
- 同一端口提供 Anthropic 与 OpenAI 兼容 API，可指向 Claude Code 等 CLI
- 支持 llama.cpp、vLLM、MLX、KoboldCpp 等多引擎与自编译社区 fork，复用已下载的 GGUF 模型
- 自带聊天、编码 agent、自定义 agent（skills/MCP）与定时任务

## 适用场景

- 在自己的 GPU 上运行 Claude Code 等 coding agent，不消耗云端 token
- 用本地模型搭建带分支聊天与语音输入的日常 AI 工作区
- 按定时计划让本地模型跑摘要或夜间测试任务
- 局域网内多设备通过浏览器访问本机模型服务

## 场景标签

`推理引擎` `编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L24: That starts a local daemon, opens the app in your browser, and picks the right inference engine
> L42: TurboLLM speaks the **Anthropic and OpenAI APIs** on the same port, so the tools you already use
> L120: or you need training or fine-tuning. TurboLLM is inference only.

## 星数曲线

```mermaid
xychart-beta
    title "mohitsoni48/TurboLLM 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-07", "2026-12-17", "2026-12-24"]
    y-axis "stars" 297 --> 305
    line [298, 300, 301, 304]
```

2026-11-25 298 → 2026-12-24 304（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `718f11dc76e4` · [字段定义](../../DATASET.md)*
