# jandiradmin/ExoKey

⭐ 5 · Swift · MIT · 推送 2026-12-05 · [GitHub](https://github.com/jandiradmin/ExoKey) · [官网](https://exokey.top) · 个人维护

**macOS 键盘布局自动纠正与本地 AI 补全的菜单栏工具**

ExoKey 是 macOS 菜单栏应用，修正英文/俄文/乌克兰文布局下打错的文本（基于约 480 万词条的词形词典检查），并纠错拼写、学习用户词典、支持按应用切换布局、剪贴板历史、计算器、翻译行等。AI 部分为可选项：通过 llama.cpp 在本地运行 Qwen3-4B 模型生成行内补全与翻译，模型从设置中按需下载（2.5 GB / 4.3 GB），亦可仅用词典的轻量模式。全部处理在本机进行，文本不上传。要求 macOS 13+ 与 Apple Silicon；安装通过 Releases 下载或 Homebrew。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ~480 万词形词典的布局纠正与拼写纠错（Tab 应用、可撤销并学习为例外）
- 可选本地 AI 补全：llama.cpp 运行 Qwen3-4B，仅展示模型置信部分，含轻量词典模式
- 翻译行、剪贴板历史、按应用布局切换、ExoCalc 计算器等输入辅助功能
- 密码字段与终端/代码编辑器默认排除，文本不离机

## 适用场景

- 在俄/乌/英布局间切换时把打错的整段文字即时纠正
- 完全离线的本地输入自动补全
- 按应用记忆键盘布局、剪贴板历史与短语快速插入

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: ExoKey fixes text typed in the wrong keyboard layout on macOS (English, Russian, Ukrainian) and suggests the next wo
> L26:  - Runs a local Qwen3-4B model through llama.cpp. You download it from Settings: 2.5 GB fast or 4.3 GB accurate.

## 星数曲线

```mermaid
xychart-beta
    title "jandiradmin/ExoKey 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-05 4 → 2026-12-07 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `3767d2a334d4` · [字段定义](../../DATASET.md)*
