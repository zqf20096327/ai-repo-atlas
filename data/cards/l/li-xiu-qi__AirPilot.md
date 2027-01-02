# li-xiu-qi/AirPilot

⭐ 4 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/li-xiu-qi/AirPilot) · 个人维护 · 中文 README

**Windows 优先的开源桌面语音控制 agent，可驱动 Claude Code 与桌面应用**

AirPilot 是一个以 Windows 10/11 为主的桌面 agent：悬浮语音条让用户语音控制电脑，可在任务中途打断并重定向（本地 Silero VAD），驱动 Claude Code、Codex 及任意桌面应用，并自动跟随新窗口做视觉核验与语音回报。支持外部 OpenAI 兼容 API（DeepSeek、Kimi、Qwen、StepFun、OpenAI）与本地 llama.cpp/Ollama 模型混合使用，视觉与语音链路可自由组合。macOS/Linux 为预览版；Linux 依赖 xdotool/xprop，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Silero VAD 支持任务中途语音打断并保留上下文
- 外部 API 与 llama.cpp/Ollama 本地模型可混合配置
- 透明点击穿透 overlay，敏感操作（删除/发送/支付）先询问，密码输入框始终拦截
- 驱动终端 agent 后自动跟随弹出的窗口并做视觉验证

## 适用场景

- 免手操作电脑：语音下达目标让 agent 操控桌面应用
- 用语音驱动 Claude Code/Codex 完成编码与文档任务
- 隐私需求下全本地运行视觉与 ASR，屏幕帧和音频不出本机

## 场景标签

`GUI 自动化` `语音 Agent` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L21: Closed desktop agents (like OpenAI Skydive) lock you into monthly subscriptions and fixed cloud models, while most 
> L46: - **External APIs + local models, freely mix-and-match**: MIT licensed with zero seat fees or platform quotas. **No

## 星数曲线

```mermaid
xychart-beta
    title "li-xiu-qi/AirPilot 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6a908436d22d` · [字段定义](../../DATASET.md)*
