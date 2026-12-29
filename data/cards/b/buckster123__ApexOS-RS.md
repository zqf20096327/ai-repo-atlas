# buckster123/ApexOS-RS

⭐ 13 · Rust · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/buckster123/ApexOS-RS) · 个人维护

**运行在自有硬件上的持久化 Rust AI agent 系统**

以纯 Rust 实现的 agentic 操作系统，常驻用户自有硬件（Pi Zero 2W 到多 GPU 工作站），具备持久记忆图、表情面部、语音（Kokoro TTS/Whisper STT）与 LAN 组群通信（BLE/USB courier）。核心机制：能力与身份存于模型权重之外（soul.md 与进程外记忆库），工具执行经 openat2/Landlock/systemd 服务隔离；支持热切换推理后端并保持记忆连续；daemon 可在 LLM diff 审查与测试通过后自我重编译，root watchdog 在启动失败时自动回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 能力与身份存于模型权重之外，可中途热切换推理后端且记忆不断
- 确定性 Rust 安全 shell：openat2/Landlock 限制、三特权分离工具服务
- 自我重写二进制：LLM diff 审查 + cargo test + root watchdog 自动回滚
- 四级组群网络：Wi-Fi/mDNS、ESP32-S3 BLE gossip、加密 USB courier

## 适用场景

- 在树莓派等自有低功耗硬件上运行常驻 AI agent
- 断网环境下通过 BLE/USB 在多节点间保持组群通信
- 本地化运行带持久记忆与语音界面的桌面助手

## 场景标签

`AI 助手` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### A pure-Rust agentic operating system that *lives on the hardware in your drawer* — remembers, dreams, gossips ov
> L19: > An agent whose competence and identity live *outside* the model weights (`soul.md`, policy, and an out-of-process
> L84: ## 🚀 Quick Install & Operations

## 星数曲线

```mermaid
xychart-beta
    title "buckster123/ApexOS-RS 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-10", "2026-12-16", "2026-12-29"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-11-30 10 → 2026-12-29 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `a01ee6ac7086` · [字段定义](../../DATASET.md)*
