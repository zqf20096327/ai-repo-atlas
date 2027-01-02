# Jelly10086/Nekodive

⭐ 8 · Kotlin · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Jelly10086/Nekodive) · 个人维护 · 中文 README

**Android 上的多模态 AI Agent 手机操作客户端**

面向 Android 13+ 设备的 LLM Agent 应用：用户配置自己的模型 API Key 或账号后，可通过悬浮窗胶囊与语音控制让多模态模型执行手机上的操作。提供三种执行模式：无障碍模式（免 Root）、Shizuku 模式（经 ADB 执行输入与截图）、Root 模式（守护进程与特权截屏，支持虚拟屏隔离）。内置 14 家模型服务商预设，兼容 OpenAI、Anthropic、Gemini 三类协议，支持自定义接口、本地 MCP 服务与语音转写。Releases 提供 APK 安装包，也可自行构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无障碍/Shizuku/Root 三种执行模式，含虚拟屏隔离运行
- 内置 14 家模型服务商预设并支持任意兼容协议的自定义接口
- 支持本地 MCP 服务与语音转写配置
- 提供 APK 安装包与 Gradle 源码构建两种获取方式

## 适用场景

- 用自然语言和语音让 AI Agent 代为操作手机界面
- 在屏蔽无障碍点击的界面通过 Shizuku 模式执行操作
- 接入自有 API Key 的多模态模型驱动手机自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: 2. 在「设置 → 模型提供商」里填写你自己的 API Key，或登录已支持的账号连接，然后选定要使用的多模态模型。
> L56: 除内置预设外，也支持手动添加任意兼容 OpenAI、Anthropic 或 Gemini 协议的自定义接口，并支持本地 MCP 服务与语音转写配置。

## 星数曲线

```mermaid
xychart-beta
    title "Jelly10086/Nekodive 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-28 7 → 2027-01-02 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d694e066d554` · [字段定义](../../DATASET.md)*
