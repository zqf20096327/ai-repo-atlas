# saadkamal/opensky

⭐ 8,474 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/saadkamal/opensky) · [官网](https://saadkamal.github.io/opensky/) · 个人维护

**语音/文字控制桌面的开源 AI 桌面代理，跨三平台**

Opensky 是一个跨 macOS、Windows 与 Linux 的 Electron 桌面代理：用户通过语音或文字指示其打开应用、定位按钮、点击、滚动和输入。接入方式包括 ChatGPT 账号登录、自有 API key（OpenAI/Google/OpenRouter/DeepSeek 等）、本地模型（1.9 GB 下载）或自建 OpenAI 兼容服务器（Ollama、vLLM、LM Studio 等）。Mac/Windows 默认本地语音识别；操作前对发送、购买、删除等动作弹窗确认；支持编号选点、工作流保存、多语言界面与 74 语言 README。MIT 许可，提供安装包、AppImage 与源码构建。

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

- 语音或文字控制桌面：打开应用、定位按钮、点击、滚动、输入
- 四种模型接入：ChatGPT 账号、API key、本地模型、自建 OpenAI 兼容服务器
- Mac/Windows 默认本地语音转文字；Linux 需自配 Whisper
- 操作前确认机制与 show numbers 编号选点、本地工作流

## 适用场景

- 语音指挥电脑完成购物比价、打开应用等桌面操作
- 不希望屏幕和语音离开本机的本地模型用户
- 把每日重复的桌面操作序列保存为工作流

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Opensky is a free AI desktop agent for macOS, Windows and Linux.** Tell it what to do by voice or text. It can ope
> L63: |**Keep it on this Mac** or **this PC**|Private and free after one 1.9 GB download. Nothing you say or show leaves 
> L132: |Access|Free under the MIT license. Built-in commands need no account. Hosted models can cost extra.|Eligible Chat

## 星数曲线

```mermaid
xychart-beta
    title "saadkamal/opensky 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 9286
    line [345, 1321, 4598, 5569, 6105, 6524, 7045, 7402, 7817, 8107, 8474]
```

2026-12-16 345 → 2026-12-26 8,474（+8,129）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f3aa2add3fef` · [字段定义](../../DATASET.md)*
