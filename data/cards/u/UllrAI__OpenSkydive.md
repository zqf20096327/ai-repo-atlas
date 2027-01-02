# UllrAI/OpenSkydive

⭐ 70 · Swift · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/UllrAI/OpenSkydive) · [官网](https://openskydive.run/) · 组织维护 · 中文 README

**macOS 上的开源屏幕语音/文字指引与可中断操作助手**

面向 macOS 用户的 SwiftUI 原生应用，自称 OpenAI Skydive 的独立开源替代品。用户在工作窗口内通过语音或文字请求帮助，应用提供屏幕指引（指向控件但不点击）、在设备上转写的语音输入，以及可暂停、核对后继续或停止的可中断操作；视觉请求将前台窗口发送至 OpenRouter。Mac 预览需 macOS 14+ 且为 Apple silicon，预览为 ad hoc 签名未经 Apple 公证；另提供无需账号、API key 或麦克风权限的浏览器演示。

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

- 语音或文字发起屏幕指引，指向控件但不代替点击
- 语音在本地 Mac 上转写，视觉请求经 OpenRouter 处理
- 任务可中断：暂停后核对窗口，可选择继续或停止
- 浏览器演示离线运行，无需账号、API key 或屏幕/麦克风权限

## 适用场景

- 在不离开当前窗口的情况下询问界面元素位置
- 通过语音或文字触发并中途修正自动化操作
- 对比了解 OpenAI Skydive 类屏幕指引能力的开源实现

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16: OpenSkydive is an independent, open-source alternative to OpenAI Skydive for macOS. The native SwiftUI app lets you
> L69: |Voice and text|Input states, English presets and typed keywords|Hold the shortcut to talk or type a correction. Sp
> L71: |Model and privacy|No inference or access to other apps|Exclude apps from capture. Visual requests send the front w

## 星数曲线

```mermaid
xychart-beta
    title "UllrAI/OpenSkydive 星数(近 10 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 76
    line [10, 42, 56, 63, 64, 65, 67, 69, 70, 70]
```

2026-12-17 10 → 2027-01-02 70（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e490663971ca` · [字段定义](../../DATASET.md)*
