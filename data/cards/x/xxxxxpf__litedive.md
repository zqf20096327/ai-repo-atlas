# xxxxxpf/litedive

⭐ 5 · Python · 推送 2026-12-21 · [GitHub](https://github.com/xxxxxpf/litedive) · 个人维护 · 中文 README

**面向 macOS/Windows 的语音桌面操控助手**

基于纯视觉截屏与系统级键鼠操控的语音桌面代理，采用 Realtime WebSocket 主控加独立 OpenAI 兼容 LLM 协处理器的双模型架构。屏幕抓取按平台使用 ScreenCaptureKit（macOS）与 DXGI/dxcam（Windows），以行式 DSL 指令并发执行点击、拖拽、输入等动作，支持流式写文/写码、隐私窗口自动避让、高危操作物理确认与 Token 用量统计。由 14 个 Python 模块构成，需 Python 3.10+ 与系统权限配置，用 git clone 方式安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Realtime 主控 + 独立 LLM 协处理器双模型架构，支持 wss:// 云端与 ws:// 本地端点
- 纯视觉截屏与系统键鼠操控，不绑定特定软件私有插件/API
- 行式 DSL 指令逐行并发执行，带防循环守卫与异常熔断
- 隐私护盾、高危动作物理确认与抢鼠标自动让权等安全机制

## 适用场景

- 语音指挥电脑完成打开应用、点击、输入等桌面操作
- 语音口述长文或代码并由独立 LLM 流式写入编辑器
- 看屏幕内容总结网页或讲解材料
- 处理弹窗、多显示器切换等复杂桌面自动化任务

## 场景标签

`GUI 自动化` `语音 Agent` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L3: LiteDive 是一个面向 macOS 与 Windows 的**语音桌面操控助手**，采用「**通用 Realtime 主控 + 独立 OpenAI 兼容 LLM 协处理器**」双模型架构：
> L4: - **实时主控（通用 Realtime WebSocket 接口）**：对接任意兼容 OpenAI Realtime WebSocket 协议的多模态实时模型端点（支持 `wss://` 云端或 `ws://` 本地自建服务），完
> L7: 整体基于纯视觉截屏与通用操作系统键鼠操控实现（不绑定任何特定软件私有插件/API），核心由 14 个轻量 Python 模块构成，支持跨平台运行。我们目前使用 `qwen3.8-omni-flash-realtime` 和 `dee

## 星数曲线

```mermaid
xychart-beta
    title "xxxxxpf/litedive 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-21 5 → 2026-12-23 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `446103f28c3b` · [字段定义](../../DATASET.md)*
