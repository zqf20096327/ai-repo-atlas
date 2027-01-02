# openskydive/skydive

⭐ 4 · 推送 2026-12-14 · [GitHub](https://github.com/openskydive/skydive) · 组织维护

**本地优先的开源语音控制电脑操作 agent（开发中）**

一个仍在早期原型的开源项目：用户通过语音或文本下达指令，agent 读取屏幕并在应用间点击、输入、滚动以完成任务。规划架构为 Rust 核心（agent 循环、动作 schema、安全门、快慢模型切换）、各平台屏幕捕获与无障碍树适配器（macOS/Windows/Linux），模型后端走 OpenAI 兼容 API，支持 llama.cpp、MLX 与远程端点。定位为本地优先，云端模型可选，模型可随时替换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音/文本驱动、看屏操作的 computer-use agent
- 本地优先，可用 Qwen3-VL 等开放模型在本机运行
- 模型无关：小模型处理快任务，大模型处理高精度任务
- 规划 macOS（ScreenCaptureKit/AXUIElement/CGEvent）、Windows、Linux 三平台适配

## 适用场景

- 用语音指挥电脑完成跨应用的点击与输入操作
- 在本地设备运行视觉模型驱动的桌面自动化
- 关注无障碍场景下的语音控制电脑工具

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: You tell your computer what you want, by voice or text, and an agent sees the screen and clicks, types and scrolls 
> L25: - **Model backends** that speak the OpenAI-compatible API: llama.cpp (`llama-server`), MLX and remote endpoints.

## 星数曲线

```mermaid
xychart-beta
    title "openskydive/skydive 星数(近 3 点)"
    x-axis ["2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `61979b0a60d8` · [字段定义](../../DATASET.md)*
