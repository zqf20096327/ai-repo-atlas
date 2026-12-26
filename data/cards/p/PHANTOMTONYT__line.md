# PHANTOMTONYT/line

⭐ 82 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/PHANTOMTONYT/line) · [官网](https://phantomtonyt.github.io/line/) · 个人维护

**面向 Windows/Android 的语音 agent：一句话打开并操作应用**

开源的 Skydive 风格语音 agent，运行在用户自己的 Windows PC 与 Android 手机上，覆盖已登录的应用。固定指令（打开、平铺窗口、输入计算）由纯规则处理、无需模型调用，2-4 秒内完成；开放性请求（如总结邮件）转给语言模型。语音识别与语音合成需用户自备 API key（应用内粘贴，仅存本机）。发送消息或支付类操作需显式确认。Windows 10/11 + Python 3.11+ 下通过 install.bat 安装，Android 应用为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话打开多个窗口并按象限自动平铺排列
- 固定指令走纯规则处理，无模型调用，2-4 秒完成
- 应用内粘贴 API key，密钥仅存本机、过期检测
- 同一句话可同步控制 Android 手机上的应用

## 适用场景

- 用一句话同时打开并排布多个工作应用
- 不用手操作手机，语音直达 Android 上的应用
- 在本地设备上运行 agent 并保留数据在自己机器上

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Line is an open-source, Skydive-style voice agent for your Windows PC and your Android phone** (an alternative to 
> L43: Chain as many as you like in one breath: *"open YouTube, GitHub and Maps, open the calculator and search 30 plus 44

## 星数曲线

```mermaid
xychart-beta
    title "PHANTOMTONYT/line 星数(近 8 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 87
    line [25, 53, 56, 71, 70, 75, 79, 82]
```

2026-12-19 25 → 2026-12-26 82（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `16a1e24577ae` · [字段定义](../../DATASET.md)*
