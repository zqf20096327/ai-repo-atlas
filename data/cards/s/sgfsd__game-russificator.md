# sgfsd/game-russificator

⭐ 104 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/sgfsd/game-russificator) · [官网](https://t.me/TRAPYCHINO) · 个人维护

**一键俄语化 Windows 游戏（Unity/Ren'Py/RPG Maker 及屏幕覆盖翻译）**

面向玩家的 PC 游戏俄语化工具：自动识别引擎（Unity Mono/IL2CPP、Ren'Py、RPG Maker MV/MZ/XP/VX/VX Ace），提取游戏文本并嵌入翻译，同时按原字体规格补绘西里尔字母；对 Unreal、Godot 等无法改文件的游戏以屏幕覆盖（overlay）方式实时翻译。支持离线机器翻译（OPUS-MT）、本地神经网络（Gemma 4 via llama.cpp，Vulkan 支持 NVIDIA/AMD/Intel）和用户自备 API key 的云端翻译；提供翻译表格 CSV 导出回填、试用翻译、一键回滚与游戏内 Alt+T 切换。仅支持 Windows 10/11 64 位，打包为 ZIP 免安装运行，无需 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持三种翻译途径：离线 OPUS-MT、本地 Gemma 4（llama.cpp/Vulkan）、云端 API key
- 自动向游戏字体（TTF/OTF、TextMeshPro 图集、位图字体）补绘西里尔字母
- 翻译文本超出文本框时自动缩小字号/换行（下限 60%）
- 导出/回填 CSV 翻译表与术语字典，命令行 russificator table

## 适用场景

- 把英文/日文等 Unity 或 RPG Maker 游戏整体翻成俄语
- 为朋友打包带自动定位安装器的俄语化补丁
- 用覆盖层实时翻译 Unreal/Godot 游戏的屏幕文字
- 先试用翻译 20 行评估质量再决定是否全程翻译

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Автоматическая русификация PC-игр на Unity, Ren'Py и RPG Maker — и живой перевод поверх
> L99: 3. **«Русифицировать»**: программа найдёт текст, переведёт, встроит перевод и исправит шрифты.
> L144: |1|**Машинный переводчик** (OPUS-MT, офлайн)|любой, даже очень старый ПК|~245 МБ, 2 ГБ ОЗУ|черновое, дословное|

## 星数曲线

```mermaid
xychart-beta
    title "sgfsd/game-russificator 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-20", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 88 --> 105
    line [89, 90, 93, 94, 95, 96, 97, 99, 101, 104, 104]
```

2026-12-03 89 → 2027-01-01 104（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `83ac8dd80447` · [字段定义](../../DATASET.md)*
