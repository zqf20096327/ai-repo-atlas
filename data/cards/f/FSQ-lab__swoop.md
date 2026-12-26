# FSQ-lab/swoop

⭐ 4 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/FSQ-lab/swoop) · 组织维护 · 中文 README

**跨平台桌面 computer-use agent：流式 DSL 驱动 GUI 自动化**

FSQ-Lab 开源的桌面 computer-use agent，提供 TUI 与 headless CLI 两种运行方式：以流式行式 DSL 描述桌面操作，按 4 FPS 视觉采样感知屏幕变化，高风险动作默认暂停等待人工确认，支持毫秒级物理鼠标接管中断。模型无关设计，通过 /login 或 --provider 配置多种后端，支持多轮会话、语音输入（可选安装）与 JSONL 计时日志。需 Python 3.11+，macOS 需授权屏幕录制与辅助功能权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式行式 DSL + 4 FPS 视觉感知的实时桌面操作（README 称 TTFA ~3s）
- 高风险动作人工确认与物理鼠标接管中断等安全机制
- 模型无关：支持 GitHub Copilot / OpenAI / Gemini / OpenAI 兼容端点
- TUI 斜杠命令与 headless --once/--smoke CLI 两种使用形态

## 适用场景

- 用自然语言指令让 agent 自动完成桌面多步 GUI 任务
- 需要人工确认高风险键盘/鼠标操作的安全自动化
- 通过 OpenAI 兼容端点接入本地视觉模型执行桌面任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Fast, cross-platform desktop computer-use agent with streaming line-DSL, 4 FPS visual-settle perception, and Human
> L13: > **Why Swoop?** Inspired by the real-time desktop computer-use direction popularized by OpenAI Skydive, `swoop` is
> L103: |**GitHub Copilot**|`copilot`|OAuth Device Flow (`/login`) or `GITHUB_COPILOT_TOKEN`|`gpt-5.6-sol-fast`, `gpt-5.4-

## 星数曲线

```mermaid
xychart-beta
    title "FSQ-lab/swoop 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-19 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c3a99e5f78ca` · [字段定义](../../DATASET.md)*
