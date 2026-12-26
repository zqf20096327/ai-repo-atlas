# UllrAI/OpenSkydive

⭐ 67 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/UllrAI/OpenSkydive) · [官网](https://openskydive.run/) · 组织维护 · 中文 README

**macOS 语音/文本屏幕引导与可中断桌面操作的开源工具**

面向 macOS 的原生 SwiftUI 应用（macOS 14+，Apple silicon），用户在当前工作窗口内通过语音或文本请求帮助：应用指向控件进行屏幕引导，并支持可暂停、可中断的操作执行，中途可修改指令。语音在设备本地转录；视觉请求将前台窗口内容发送至 OpenRouter。另有无需账号与 API key 的离线浏览器演示（内置三个示例任务，本地状态机模拟）。Mac 预览为 ad hoc 签名，未经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕引导：指向当前窗口控件而不点击
- 可中断任务：中途修改指令或用关键词/Esc 停止
- 语音在本地 Mac 上转录，可排除应用不被截屏
- 浏览器演示离线运行，无需账号、API key、麦克风或屏幕权限

## 适用场景

- 不动手操作时用语音让助手完成界面设置
- 任务执行到一半改主意，中断或纠正进行中的操作
- 在离线浏览器演示中体验任务流程而不授予任何权限

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: OpenSkydive is an independent, open-source alternative to OpenAI Skydive for macOS. The native SwiftUI app lets you
> L71: |Model and privacy|No inference or access to other apps|Exclude apps from capture. Visual requests send the front w

## 星数曲线

```mermaid
xychart-beta
    title "UllrAI/OpenSkydive 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26"]
    y-axis "stars" 5 --> 72
    line [10, 42, 56, 63, 64, 65, 67, 67]
```

2026-12-17 10 → 2026-12-26 67（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ebbe58223e02` · [字段定义](../../DATASET.md)*
