# nevermore-glimpse/pkmn_translator

⭐ 19 · Ruby · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nevermore-glimpse/pkmn_translator) · 个人维护 · 中文 README

**面向宝可梦同人游戏汉化的批量翻译工具，用本地/云端大模型**

面向 Pokémon Essentials 类同人游戏的汉化工具：提取游戏已编译文本导出 txt，调用 Ollama 本地模型或 OpenAI 兼容云端 API 批量翻译，提供术语表替换、控制码保护、上文参考、断点续传缓存、自动检查与重翻、术语冲突处理、手工改句写回等功能；另含 PBS 编辑、开启 DEBUG、存档编辑、中文文本处理插件编译、地图事件文本写回。Windows 提供独立 exe，也可源码运行，带 GUI 与 CLI 两种界面。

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

- 本地 Ollama 翻译数据不出本机，另支持 OpenAI 兼容云端 API
- 术语表辅助翻译、控制码保护、断点续传、自动检查与重翻
- 无需开调试即可提取并编译回游戏文本，含 PBS/存档/DEBUG 辅助功能
- 支持 Ollama / llama.cpp / LM Studio / 自定义 OpenAI 兼容后端一键切换

## 适用场景

- 批量汉化宝可梦同人游戏的文本文件
- 用本地模型翻译、避免数据上传云端
- 利用术语表统一官方译名并处理控制码

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: 使用本地 Ollama 大模型批量翻译宝可梦同人游戏文本文件，支持术语表、
> L23: - 📤 **文本提取 / 编译** — 不用进游戏、不用开调试，直接读游戏已编译的原文表导出 `intl.txt`，翻译完再编译回游戏能读的语言文件（菜单 1）
> L149: 1. 选 `2` → 选源/目标语言 → 弹窗选择要翻译的 `.txt` 文件

## 星数曲线

```mermaid
xychart-beta
    title "nevermore-glimpse/pkmn_translator 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-13", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-27 17 → 2026-12-26 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `01ed81f892fa` · [字段定义](../../DATASET.md)*
