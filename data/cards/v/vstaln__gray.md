# vstaln/gray

⭐ 32 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/vstaln/gray) · [官网](https://gray.alignment.id) · 个人维护

**终端编码 Agent：单 Rust 二进制，自选模型**

以单个静态 Rust 二进制分发的终端编码 Agent：工具仅限 Bash，会话以 JSONL 保存并可恢复，带自动压缩的上下文窗口、技能、插件与定时任务机制。通过 /models 选择供应商与模型，支持 Claude、OpenAI 兼容端点及经 Ollama 的本地模型，使用用户自己的 API key。提供 Linux/macOS/Windows 安装脚本、Linux 与 macOS 桌面应用，需从源码构建时用 cargo。README 提示其以用户权限运行模型生成的 shell 命令且无内置沙箱，不信任任务建议用容器或 VM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单个静态 Rust 二进制，终端编码 Agent
- JSONL 会话保存与恢复，自动压缩上下文窗口
- 支持 Claude、OpenAI 兼容端点与 Ollama 本地模型
- 插件系统覆盖技能、记忆与定时任务

## 适用场景

- 在终端里让 AI 代理完成编码任务
- 用自有 API key 接入多家模型供应商
- 在无沙箱需求下以用户权限运行模型生成的命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A terminal coding agent. One Rust binary, your choice of model.
> L38: In Gray, type `/models` to pick a provider and model. Use Claude, an OpenAI-compatible endpoint, or a local model t

## 星数曲线

```mermaid
xychart-beta
    title "vstaln/gray 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-12", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 27 --> 33
    line [28, 29, 30, 32, 32]
```

2026-11-30 28 → 2026-12-29 32（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `029854169b78` · [字段定义](../../DATASET.md)*
