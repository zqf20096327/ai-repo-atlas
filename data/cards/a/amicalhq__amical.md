# amicalhq/amical

⭐ 1,766 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/amicalhq/amical) · [官网](https://amical.ai) · 组织维护

**macOS/Windows 离线语音听写工具，按住说话即转文字**

基于 Electron 的桌面听写应用：按住快捷键说话，文字插入任意应用的光标处；本地运行 Whisper/Parakeet 模型（经 whisper.cpp 推理，Metal/Vulkan GPU 加速），支持 99 种语言、离线使用、无账号。提供自定义词表、文本替换、snippets 触发短语、Markdown 笔记、历史转录回放。可通过接入自有模型（Ollama/LM Studio/OpenRouter）对转录结果按当前应用做格式化。本地模型需 macOS 15+。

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

- 本地 Whisper/Parakeet 转录，离线可用，支持 99 种语言
- whisper.cpp 推理，Metal（macOS）/Vulkan（Windows）GPU 加速
- 接入自有语言模型后按活动应用格式化输出
- 自定义词表、替换规则与 snippets 快捷插入

## 适用场景

- 在任意应用中用语音替代键盘输入
- 无网络环境下本地离线转录
- 邮件、聊天、笔记场景按应用格式化听写内容

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L19:  Free, open source voice typing for macOS and Windows.
> L73: Amical downloads a speech model once, then transcribes on your computer, also
> L95: Amical runs these models with whisper.cpp,

## 星数曲线

```mermaid
xychart-beta
    title "amicalhq/amical 星数(近 25 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1651 --> 1776
    line [1661, 1663, 1668, 1672, 1673, 1674, 1676, 1695, 1706, 1716, 1718, 1720, 1725, 1731, 1734, 1736, 1740, 1742, 1744, 1748, 1752, 1755, 1757, 1758, 1766]
```

2026-12-01 1,661 → 2026-12-31 1,766（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `17ca5d07d516` · [字段定义](../../DATASET.md)*
