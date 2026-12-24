# vstaln/gray

⭐ 30 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/vstaln/gray) · [官网](https://gray.alignment.id) · 个人维护

**终端编码 AI agent：单 Rust 二进制，自带会话与工具**

Gray 是一个以单个静态 Rust 二进制分发的终端编码 agent。工具集为纯 Bash 执行，会话以 JSONL 格式保存并可恢复，上下文窗口可自动压缩；通过 skills 与 plugins 机制扩展能力，含 memory 与定时任务（cron）。通过 /models 命令选择 provider 与模型，支持 Claude、OpenAI 兼容端点及通过 Ollama 接入本地模型，使用用户自己的 API key。README 提示其以用户权限运行模型生成的 shell 命令且无内置沙箱，不受信任务建议用容器或 VM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态 Rust 二进制分发，curl 脚本安装
- JSONL 会话保存/恢复与自压缩上下文窗口
- skills、plugins、memory 与 cron 定时任务扩展
- 接入 Claude、OpenAI 兼容端点或 Ollama 本地模型

## 适用场景

- 在终端里让 agent 编码、修改仓库代码
- 恢复此前的编码会话继续工作
- 用本地模型通过 Ollama 驱动编码 agent
- 通过插件配置定时任务与记忆能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A terminal coding agent. One Rust binary, your choice of model.
> L26: In Gray, type `/models` to pick a provider and model. Use Claude, an OpenAI-compatible endpoint, or a local model t

## 星数曲线

```mermaid
xychart-beta
    title "vstaln/gray 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-12", "2026-12-23", "2026-12-24"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-25 27 → 2026-12-24 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b0911c5cf2dc` · [字段定义](../../DATASET.md)*
