# isma-is-dev/opendive

⭐ 3 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/isma-is-dev/opendive) · 个人维护

**本地优先的开源桌面助手：自然语言对话与控制电脑**

基于 Rust/Tauri 的桌面应用，用户可通过文本或语音与电脑交互：流式对话、Live Mode 计算机操作（原生动作→无障碍树→视觉 OCR 三级回退）、语音听写与本地急停词、屏幕标注引导、通过 OpenCode 委托编程任务。模型无关：内置 Ollama/llama.cpp/LM Studio/vLLM 本地后端与多家云服务商，离线配置无需 API key。Windows 11 为已验证平台，macOS/Linux 为实验性适配。MIT 许可，开发阶段功能未经签名发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Live Mode 计算机操作：原生动作→无障碍树→视觉 OCR 三级回退，带 HUD 与确认机制
- 模型无关：内置 Ollama/llama.cpp/LM Studio/vLLM 本地端点与云服务商配置
- 本地语音活动检测与无需 LLM 的本地急停词
- 权限引擎：敏感操作需具体确认，凭据捕获始终被阻止

## 适用场景

- 用语音或文本让助手打开应用、查找文件、操作窗口
- 离线/隐私场景下用本地模型控制电脑
- 需要逐步视觉引导操作应用界面
- 接入 OpenCode 服务器进行编程会话

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5: OpenDive is an open source (MIT), local-first desktop assistant that
> L6: lets you talk to and control your computer with natural language — typed or
> L7: spoken — while using **any model**: free models, local models (Ollama,

## 星数曲线

```mermaid
xychart-beta
    title "isma-is-dev/opendive 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b4d409bcaa93` · [字段定义](../../DATASET.md)*
