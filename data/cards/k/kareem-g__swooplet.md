# kareem-g/swooplet

⭐ 78 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/kareem-g/swooplet) · [官网](https://huggingface.co/kareemgameel/Swooplet-Omni-2B) · 个人维护

**本地运行的语音/文字操控电脑的小型 AI 模型与应用**

Swooplet 由一个 2.2B 参数的 Swooplet-Omni 模型和一个桌面应用（Rust/Tauri）组成：用户说话或打字，模型读取屏幕元素并输出 click/type/window 等动作指令，在本地完成打开应用、按键、输入文字、滚动、屏幕标注等操作，多步任务可串联执行。默认全程本地离线，也支持切换到外部模型服务。当前为早期测试版本，应用在 Mac（M1+，dmg 安装包）与 Linux（deb 包，X11）上测试运行，Windows 仅模型可用，Wayland 支持尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一本地模型同时处理语音识别、屏幕感知与动作决策
- 模型可单独下载在自有程序中使用（全平台）
- 支持切换到 OpenAI 格式兼容的外部模型服务
- 删除、发送、购买等风险动作需用户确认

## 适用场景

- 语音口述让电脑打开应用、点击按钮、输入文字
- 用一句话完成多步操作流程
- 离线环境下在不联网的电脑上控制桌面

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L6:  One small AI model that sees, hears, clicks, types, scrolls, writes and draws. It runs on your own computer, withou
> L166: Swooplet runs a local live-control runtime in the spirit of OpenSkydive: a streaming voice lane, an optional async
> L171:      └────────► Swooplet model ◄────┘◄── list of buttons, fields, menus and apps on the screen

## 星数曲线

```mermaid
xychart-beta
    title "kareem-g/swooplet 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 9 --> 84
    line [15, 68, 72, 76, 78]
```

2026-12-18 15 → 2026-12-22 78（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7e5d581e1ec6` · [字段定义](../../DATASET.md)*
