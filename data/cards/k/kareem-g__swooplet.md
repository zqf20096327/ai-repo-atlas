# kareem-g/swooplet

⭐ 76 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/kareem-g/swooplet) · [官网](https://huggingface.co/kareemgameel/Swooplet-Omni-2B) · 个人维护

**本地运行的语音/文本控制电脑的小型 AI 模型与应用**

一个 2.2B 参数（约 1.4 GB）的端侧模型 Swooplet-Omni 加桌面应用：读取屏幕按钮与字段、接收语音或文字指令，输出点击、输入、滚动、开窗等动作序列，可执行多步任务并在删除/发送前请求确认。应用以 dmg（Mac）与 deb（Linux X11）分发，模型首次启动时从 Hugging Face 下载；也可在设置中改用其他 provider。模型单独可在三平台使用。声明为 early test version，Windows 版应用尚不能控制电脑。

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

- 本地模型直接决定点击/输入/开窗等动作，自研模型时可完全离线
- 语音全双工输入（Earlybird-29M 转写），支持多步连续任务与中断改令
- 设置中可指向任意模型文件或 OpenAI 格式的远端 provider
- 提供 ScreenSpot v2 / GroundCUA 与自建测试集的分数表

## 适用场景

- 用语音或一句话让电脑完成多步桌面操作
- 无网络环境下在 Mac/Linux 本机做语音控制
- 把 Swooplet-Omni-2B 模型嵌入自己的程序（含 Windows）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Tell your computer what to do. Type it or say it, and Swooplet does it.
> L6:  One small AI model that sees, hears, clicks, types, scrolls, writes and draws. It runs on your own computer, withou
> L161: Swooplet runs a local live-control runtime in the spirit of OpenSkydive: a streaming voice lane, an optional async

## 星数曲线

```mermaid
xychart-beta
    title "kareem-g/swooplet 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 9 --> 82
    line [15, 68, 72, 76]
```

2026-12-18 15 → 2026-12-21 76（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `69901a3423ec` · [字段定义](../../DATASET.md)*
