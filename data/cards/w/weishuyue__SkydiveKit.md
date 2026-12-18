# weishuyue/SkydiveKit

⭐ 43 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/weishuyue/SkydiveKit) · [官网](https://weishuyue.github.io/SkydiveKit/) · 个人维护 · 中文 README

**Windows 桌面 computer-use 实验工具：可中断、可审批地执行任务**

以 Rust + Tauri 构建的 Windows 桌面自动化实验项目，受 OpenAI Skydive 启发但独立开发。将屏幕截图与任务发给视觉语言模型，由模型提出单步动作，应用经形状/边界/按键校验后执行并复核截图确认生效；支持鼠标移动或 Esc 随时接管、一次审批 120 秒过期、局部窗口截图。控制器可选本地指令、Windows OCR、Ollama 本地视觉模型或 DeepSeek/OpenAI 云端模型。提供无需 API key 的离线浏览器模拟 playground 与带审批失效测试的示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- stale-screen 检查：目标像素变化时拒绝旧审批（36 项浏览器模拟检查）
- 单帧共享与单动作审批分离，审批 120 秒过期且不重试部分输入
- 多控制器：本地解析、Windows OCR、Ollama 本地视觉模型、DeepSeek/OpenAI 云端模型
- 零 key 离线 playground：确定性模拟、双语命令语法、轨迹导出 JSON

## 适用场景

- 让视觉模型按自然语言指令操作 Windows 窗口并逐动作审批
- 离线复现与演练 agent 审批失效场景（切换收件人后旧批准被拒绝）
- 用 Ollama 本地视觉模型在不上传云端的情况下驱动桌面操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Run a Windows task. Take over at any time. Check what actually changed.
> L15: This **browser example** uses SkydiveKit’s Rust planner with DeepSeek Flash to locate controls in Squoosh. The mode
> L99: OpenAI's launch post describes continuous desktop video, streaming voice, in-flight steering and real-time safeguar

## 星数曲线

```mermaid
xychart-beta
    title "weishuyue/SkydiveKit 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 24 --> 44
    line [25, 43]
```

2026-12-17 25 → 2026-12-18 43（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6b4f764fe22d` · [字段定义](../../DATASET.md)*
