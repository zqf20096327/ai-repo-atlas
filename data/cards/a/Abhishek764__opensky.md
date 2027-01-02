# Abhishek764/opensky

⭐ 153 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Abhishek764/opensky) · [官网](https://abhishek764.github.io/opensky/) · 个人维护

**开源桌面智能体：语音/文字指挥电脑执行点击输入**

受 OpenAI Skydive 启发的独立开源桌面代理：按快捷键后以语音或文字下达指令，程序读取屏幕并执行点击、拖拽、滚动、输入与快捷键操作，用户可随时接管或中断。Windows 上通过 UI Automation 读取控件列表让模型按编号按压；高风险动作（发送/支付/删除）需用户确认；常驻语音监听用本地 Parakeet 模型转录。通过 OpenAI 兼容 API 接入多种模型服务商，也支持本地模型。Windows 提供安装包，macOS/Linux 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕截图驱动的操作循环，每批次动作后自动刷新截图
- Windows UI Automation 控件编号按压与本地常用命令直通路径
- 高风险动作确认机制与可见的引导光标/圈注覆盖层
- 本地语音转录（NVIDIA Parakeet），截图不落盘

## 适用场景

- 用一句话让电脑打开设置、回复邮件、整理窗口
- 不方便用鼠标键盘时以语音驱动桌面操作
- 指定本地模型避免截图外发

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  An open-source desktop agent that sees your screen, clicks, types, and draws on top of your apps.
> L22: OpenSky is a free, open-source take on the idea behind OpenAI's
> L180: OpenSky talks to every provider through the OpenAI-compatible Chat Completions

## 星数曲线

```mermaid
xychart-beta
    title "Abhishek764/opensky 星数(近 16 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 168
    line [3, 24, 64, 89, 110, 115, 123, 126, 131, 134, 138, 141, 143, 151, 153, 153]
```

2026-12-16 3 → 2027-01-02 153（+150）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8dc09c167542` · [字段定义](../../DATASET.md)*
