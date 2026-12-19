# SidK2003/Quick-Meaning-Finder

⭐ 25 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/SidK2003/Quick-Meaning-Finder) · 个人维护

**Windows 托盘应用：划词后本地 LLM 弹窗解释词句**

面向 Windows 用户的划词解释工具：选中任意文本后通过浮动按钮、热键（Ctrl+Shift+Space）或即时模式触发，由本地 llama-server 运行的 Qwen 模型生成英文解释并在弹窗展示。解释结果缓存于 data/cache.db 以便重复查询；默认 180 秒无请求后卸载模型释放 RAM/VRAM，空闲时约占 50 MiB 内存。支持排除指定进程与全屏 Direct3D 游戏，配置经 data/config.json 管理。仅支持 64 位 Windows 10/11 与 Python 3.10+，需联网完成首次下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词即弹出本地模型生成的解释，离线运行
- 模型 180 秒空闲后自动卸载，空闲约 50 MiB 内存
- 解释结果持久缓存（data/cache.db）
- 可选 NVIDIA GPU（CUDA）或 CPU 运行，托盘菜单可切换

## 适用场景

- 阅读英文资料时随手划词查释义不打断流程
- 隐私场景下不联网获得本地词句解释
- 全屏游戏外快速查询选中文本含义

## 场景标签

 · 领域:桌面工具/AI 助手

## 证据(README 行号)

> L3: Quick Meaning Finder is a Windows tray app that explains selected text in plain English in a popup. It uses a local 
> L11: Requires 64-bit Windows 10 or 11 and Python 3.10 or newer with Tkinter. Setup needs internet access to download dep

## 星数曲线

```mermaid
xychart-beta
    title "SidK2003/Quick-Meaning-Finder 星数(近 8 点)"
    x-axis ["2026-12-06", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 1 --> 26
    line [3, 14, 17, 18, 21, 22, 24, 24]
```

2026-12-06 3 → 2026-12-19 24（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `67aaee954464` · [字段定义](../../DATASET.md)*
