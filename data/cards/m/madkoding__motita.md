# madkoding/motita

⭐ 10 · Go · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/madkoding/motita) · [官网](https://madkoding.github.io/motita/) · 组织维护

**纯 Go 单二进制自主 AI agent，用确定性检查判定任务完成**

以单个静态二进制分发的自主编码 agent：模型只提出动作，沙箱执行，由用户定义的确定性检查（从 Makefile/go.mod/package.json/Cargo.toml/pytest 自动检测）决定任务是否完成，模型无权自行声明 PASS；失败会把真实错误输出回传给模型。支持并行后台 agent（各自 git worktree/分支）、命令守卫（拦截 rm -rf 等危险命令）、TUI 与 127.0.0.1 网关提供的 Web UI。通过订阅或 API key 接入多家模型服务。安装脚本依赖 OpenSSL 3 验签，需 root 之外无需权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性检查门控：只有检查通过才能声明任务完成，无信任模式
- 单静态二进制、零依赖、支持含 32 位在内的多平台，484 MB 内存可运行
- 并行后台 agent 分布在各自 git 分支，记录每 agent 时间与 token 成本
- 内建危险命令守卫与资源/网络受限沙箱

## 适用场景

- 让 agent 自动修代码并以测试/linter 通过为完成标准
- 把大任务拆给多个并行 agent 各自在分支上执行
- 通过手机或局域网设备经网关查看与控制任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L35: The model proposes an action, the sandbox runs it, your check decides. A failure goes back to the model with the re
> L48: |🔑 **Bring your own model**|OpenAI, Codex, Claude, Gemini, Copilot, Qwen, Ollama, Groq, OpenRouter, DeepSeek. Use a

## 星数曲线

```mermaid
xychart-beta
    title "madkoding/motita 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-17", "2026-12-24"]
    y-axis "stars" 7 --> 11
    line [8, 10, 10]
```

2026-10-18 8 → 2026-12-24 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3ae942dbab40` · [字段定义](../../DATASET.md)*
