# haothtrteen/deepforge-harness

⭐ 3 · Dart · MIT · 推送 2026-12-06 · [GitHub](https://github.com/haothtrteen/deepforge-harness) · 个人维护 · 中文 README

**手机上的 AI Agent 宿主：沙箱里读写文件、跑 shell、调工具干活**

Android 平台的 AI Agent 宿主应用（Flutter 构建，仅 arm64，APK 分发）。核心是 proot + Alpine rootfs 的 Linux 沙箱，含多工作区隔离、PTY 终端与按需工具链（Go/Node/Python/Rust/JDK/Android SDK）。接入 13 家 OpenAI 兼容服务商预设与本地 GGUF 推理，提供 Agent 循环、工具调用、子代理编排、MCP、联网搜索、语音与本地生图。危险操作按 read/write/exec 三档审批，联网/付费能力默认关闭；插件与 ACP 互操作仍为实验状态，部分新能力未经真机验证。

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

- proot+Alpine 真 Linux 沙箱与多工作区隔离，免 root
- 13 家服务商预设 + Chat Completions/Responses 双协议，本地 GGUF 作第 14 个 provider 接入
- Agent 工具体系：文件读写、串行 bash、MCP、子代理 task、检查点撤销
- 危险操作 read/write/exec 三档审批，联网/付费能力默认关闭

## 适用场景

- 在手机上让 agent 读写文件、跑命令、装工具链完成开发任务
- 接入多家云端模型 API 做多服务商对话与用量记账
- 离线场景用本地 GGUF 模型跑 Agent 回路或本地生图

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L16: DeepForge 是 **Android 上的 AI Agent 宿主**，不是聊天壳子，重心是「让 agent
> L9: 装一个 APK，配一个 OpenAI 兼容的 API Key，模型就能在一台完整 Linux 里替你干活：

## 星数曲线

```mermaid
xychart-beta
    title "haothtrteen/deepforge-harness 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `548c69a88dda` · [字段定义](../../DATASET.md)*
