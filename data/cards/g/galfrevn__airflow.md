# galfrevn/airflow

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/galfrevn/airflow) · [官网](airflow.computer) · 个人维护

**语音驱动的 macOS 操控代理：边说边执行电脑操作**

开源多语言语音代理，驱动 Mac 执行日常命令：打开应用/网站、滚动、复制粘贴、音量、听写等，多数命令在本地无模型运行；屏幕控件操作会先读取控件名并核验后再点击；长任务可接入可选的云端 planner（OpenRouter key 或自建服务器），返回 press #12 类短指令由本机核验执行。支持 25 个语言包，含离线演示模式。仅支持 macOS 14+ Apple Silicon；长任务可能失败且消耗云模型费用（单请求默认上限 US$10）。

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

- 边说边执行：语音命令在说完前即可开始操作本机
- 多数日常命令本地运行，无需模型；屏幕操作前核验控件存在
- 可选云端 planner 与直播对话模式，可自选 provider 与模型
- 25 个语言包，离线演示可在模拟桌面上无麦克风运行

## 适用场景

- 用语音打开应用、输入文字、控制窗口与播放
- 让 planner 执行跨步骤的长任务，如查资料并写入笔记
- 无障碍场景下用语音代替鼠标键盘操作 Mac

## 场景标签

`语音 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Airflow is an open-source, multilingual voice agent that drives a Mac. It can start working while
> L53: - **Everyday commands**, with no model: open an app or a site, tabs, windows, scroll, zoom, copy and

## 星数曲线

```mermaid
xychart-beta
    title "galfrevn/airflow 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 26 --> 32
    line [27, 30, 31, 31]
```

2026-12-25 27 → 2027-01-02 31（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f92855d0b755` · [字段定义](../../DATASET.md)*
