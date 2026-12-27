# Heerozh/PromptUGUI

⭐ 97 · C# · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Heerozh/PromptUGUI) · 个人维护

**让 Code Agent 直接生成 Unity uGUI 界面的 UI 框架**

面向 Unity 2022.3+/Unity 6+ 的 uGUI 框架，通过自研的 .ui.xml 与 .pxl 文本描述语言和运行时解析器，将描述翻译为 uGUI 层级与 Sprite 图像，目标是免除人工切图、由 Code Agent 直接产出最终视觉效果。框架提供热重载、响应式布局、XSD 语法校验 CLI、手柄/键盘导航、Addressables 热更、模态对话框与 Router 等功能；i18n 模块自动提取文本并交由 OpenAI 兼容模型翻译。安装走 Unity UPM git URL，并需配置 .NET SDK 等前置依赖及 Agent Skills 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .ui.xml/.pxl 描述语言 + 运行时解析器翻译为 uGUI 结构
- 自动 XSD Schema 校验 + 内置语法检查 CLI，支持热重载
- 自动提取 UI 文本并调用 OpenAI 兼容模型完成翻译
- 支持 Addressables 按需下载/热更与手柄键盘导航

## 适用场景

- 让 Claude Code/Codex 等 Agent 按描述直接生成 Unity 游戏界面
- 无需生图模型，用文本描述让 Agent 绘制像素风 UI 图像
- 游戏 UI 的多语言一键翻译与热更下发

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: A UI Framework friendly to Code Agents, aiming to bypassing manual asset slicing by generate final visual results di
> L45:  - Sends the strings (with surrounding context) to any OpenAI-compatible model for translation; source text may fre

## 星数曲线

```mermaid
xychart-beta
    title "Heerozh/PromptUGUI 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-26", "2026-12-27"]
    y-axis "stars" 92 --> 98
    line [93, 94, 95, 96, 97, 97]
```

2026-11-28 93 → 2026-12-27 97（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `78d32430b6fb` · [字段定义](../../DATASET.md)*
