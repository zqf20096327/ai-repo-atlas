# amicalhq/amical

⭐ 1,766 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/amicalhq/amical) · [官网](https://amical.ai) · 组织维护

**macOS/Windows 免费开源语音输入应用，本地离线转写**

基于 Electron 的桌面听写应用：按住按键说话，文字即时出现在光标处，适用于任意应用。本地运行 Whisper 与 Parakeet 语音模型（经 whisper.cpp），一次下载模型后可完全离线转写，支持最多 99 种语言；macOS 经 Metal、Windows 经 Vulkan 做 GPU 加速。可接入自选语言模型按当前应用格式化文本，支持自定义词汇、触发片段、内置 Markdown 笔记、转写历史回放与麦克风优先级。提供安装包与 Homebrew 安装；本地转写要求 macOS 15+，无 Linux 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地离线转写，模型含 Parakeet v3 与 Whisper 各规格（78 MB–3.1 GB）
- 接入 Ollama 或 OpenAI 兼容服务器按应用场景格式化文本
- 自定义词汇替换、触发片段、内置 Markdown 笔记与转写历史
- 支持最多 99 种语言与 7 种界面语言

## 适用场景

- 在任意应用中按快捷键语音输入代替打字
- 无网络环境下本地离线转写
- 连接本地 LLM 让邮件、聊天、笔记输出不同格式
- 用自己的 API key 通过托管服务做文本格式化

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19:  Free, open source voice typing for macOS and Windows.
> L73: Amical downloads a speech model once, then transcribes on your computer, also
> L95: Amical runs these models with whisper.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "amicalhq/amical 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1659 --> 1775
    line [1668, 1672, 1673, 1674, 1676, 1695, 1706, 1716, 1718, 1720, 1725, 1731, 1734, 1736, 1740, 1742, 1744, 1748, 1752, 1755, 1757, 1758, 1766, 1766]
```

2026-12-03 1,668 → 2027-01-02 1,766（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5d91166a7614` · [字段定义](../../DATASET.md)*
