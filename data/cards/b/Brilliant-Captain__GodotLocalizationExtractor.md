# Brilliant-Captain/GodotLocalizationExtractor

⭐ 3 · C# · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Brilliant-Captain/GodotLocalizationExtractor) · 组织维护 · 中文 README

**Godot 游戏本地化工具：提取文本、AI 翻译并打包补丁**

面向 Windows x64 的 Godot 本地化工具，覆盖文本提取与 CSV/JSON 编辑、AI 翻译与术语管理、图片图层替换、音频试听与配音替换、字体覆盖检查，以及统一补丁打包与可选加密封装。单个 EXE 同时提供图形界面与命令行，内置 .NET、GDRE 等组件按需释放，日常使用无需安装 SDK、Node.js 或 Godot 编辑器；图形界面依赖 WebView2 Runtime，AI 功能需自行配置模型服务。由毕星索汉化组维护。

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

- 单 EXE 双形态：图形界面与 CLI 共用同一程序
- 翻译流程保护 BBCode、占位符、换行和首尾空格
- CSV UTF-8 导出回填，支持整表译文导入与旧译文复用
- 更新下载带 SHA-256 校验

## 适用场景

- 提取 Godot 游戏文本并生成汉化补丁
- 配置模型服务对词条做批量 AI 翻译并人工审校
- 替换游戏图片、配音与字体完成本地化
- 用 CLI 脚本做批量处理

## 场景标签

 · 领域:游戏开发/本地化工具

## 证据(README 行号)

> L5:  适用于 Windows x64 的 Godot 本地化工具，支持文本提取、AI 翻译、术语管理、图片、音频与字体处理，以及本地化补丁打包。 维护：毕星索汉化组 / Bistarso Localization Team。
> L15: 程序内置 .NET、GDRE、KeyDot 和界面，运行时按需释放组件到本机缓存。日常使用无需安装 SDK、Node.js 或 Godot 编辑器。资源处理可离线进行；AI 功能使用自行配置的模型服务。关于窗口提供开源地址、版本检
> L28: |模型配置、翻译审校、术语与用量|AI|

## 星数曲线

```mermaid
xychart-beta
    title "Brilliant-Captain/GodotLocalizationExtractor 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `32638dea7a9b` · [字段定义](../../DATASET.md)*
