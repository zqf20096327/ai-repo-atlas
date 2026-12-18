# UllrAI/OpenSkydive

⭐ 56 · Swift · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/UllrAI/OpenSkydive) · [官网](https://openskydive.run/) · 组织维护 · 中文 README

**macOS 上开源的 OpenAI Skydive 替代品：语音/文本屏幕指导**

以 SwiftUI 与 AppKit 构建的 macOS 原生应用（macOS 14+，Apple silicon），用户在当前工作窗口内以语音或文本请求帮助，应用在屏幕上指向相关控件并可执行可中断的操作。语音在本地转录，视觉请求将前台窗口发送至 OpenRouter；支持中途更改指令、暂停/恢复任务、按关键词中断、将应用排除在截屏之外。另提供无需账号、API key 或麦克风的浏览器原型演示。项目自称与 OpenAI 无关联。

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

- macOS 原生 SwiftUI 应用，屏幕指向指导与可中断操作
- 语音在本地转录，视觉请求经 OpenRouter 处理
- 支持任务中途改指令、暂停/恢复与关键词中断
- 浏览器原型离线运行，无需账号或 API key

## 适用场景

- 在 Mac 上用语音或文本定位界面中的设置位置
- 执行操作中途更改要求或随时打断
- 将部分应用排除在屏幕截取之外

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L14: OpenSkydive is an independent, open-source alternative to OpenAI Skydive for macOS. The native SwiftUI app lets you
> L69: |Model and privacy|No inference or access to other apps|Exclude apps from capture. Visual requests send the front w

## 星数曲线

```mermaid
xychart-beta
    title "UllrAI/OpenSkydive 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 7 --> 45
    line [10, 42]
```

2026-12-17 10 → 2026-12-18 42（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ea774d990a6b` · [字段定义](../../DATASET.md)*
