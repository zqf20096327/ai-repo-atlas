# amicalhq/amical

⭐ 1,752 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/amicalhq/amical) · [官网](https://amical.ai) · 组织维护 · 中文 README

**macOS/Windows 本地语音打字应用：按住说话即转文字**

开源听写应用，按住快捷键说话后文字直接出现在任意应用的光标处，支持免提模式和悬浮窗输入。下载一次语音模型后在本机转录，可离线使用，无需账号，支持最多 99 种语言。底层用 whisper.cpp 运行 Whisper 与 Parakeet 模型，通过 Metal（macOS）和 Vulkan（Windows）做 GPU 加速。可接入 Ollama、OpenAI 兼容服务器或 OpenRouter 做按应用场景的文本格式化。本地转录要求 macOS 15 及以上；Windows 提供安装包，源码开发需 Node.js 24.x、pnpm、CMake 及平台工具链。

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

- 本地模型转录，可完全离线使用，无需账号
- Whisper 与 Parakeet 多档模型可选（~78 MB 至 ~3.1 GB）
- 接入自有语言模型按当前应用格式化文本
- 自定义词汇表、替换规则与 Snippets 快捷短语

## 适用场景

- 在任意应用里按住快捷键语音输入替代打字
- 离线环境下进行语音听写
- 让邮件、聊天、笔记中的口述内容自动按场景排版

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
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1644 --> 1761
    line [1653, 1659, 1660, 1662, 1661, 1663, 1668, 1672, 1673, 1674, 1676, 1695, 1706, 1716, 1718, 1720, 1725, 1731, 1734, 1736, 1740, 1742, 1744, 1748, 1752]
```

2026-11-25 1,653 → 2026-12-24 1,752（+99）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `76075a978956` · [字段定义](../../DATASET.md)*
