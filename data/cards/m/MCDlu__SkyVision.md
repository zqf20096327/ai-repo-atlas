# MCDlu/SkyVision

⭐ 4 · Python · 推送 2026-12-25 · [GitHub](https://github.com/MCDlu/SkyVision) · 个人维护 · 中文 README

**给 Windows 用户的桌面 AI Agent：看网页、答题、自动操作浏览器与桌面**

面向 Windows 桌面环境的 AI Agent 应用，围绕"看见→理解→对话→行动→完成任务"组织功能：多标签页实时监测、网页内容理解（含公式/表格/选择题）、针对标签页的问答、浏览器自动操作计划与执行、屏幕与鼠标键盘的桌面控制、多步任务规划循环。默认通过 OpenAI 兼容接口调用 DeepSeek，支持 config/models.json 配置多模型并按角色自动选择。以 PyInstaller 打包的独立 EXE 分发，无需安装 Python/Node.js；也可从源码运行（Python 3.12）。API Key 用 DPAPI 加密保存在本机，高风险操作有二次确认机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多标签页监测：每标签页独立 CDP screencast 通道与截图
- 任务规划循环：观察→模型思考→执行→记录，失败自动重试，最大步数可调
- 多模型系统：自定义 Endpoint/角色（vision/reasoning/fast/coding），API Key DPAPI 加密
- 高风险操作二次确认，提供严格/智能/YOLO 三档授权模式

## 适用场景

- 让 AI 盯着网页变化并在内容更新时收到提示
- 对当前网页内容提问、连续追问
- 给一个目标让 AI 自动完成网页上的多步任务并生成 Excel
- 用屏幕识别与鼠标键盘控制操作桌面软件与整理文件

## 场景标签

`浏览器自动化` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: SkyVision 是一个 Windows 独立的桌面 AI Agent（不是普通聊天机器人）。它的能力围绕“**看见 → 理解 → 对话 → 行动 → 完成任务**”展开：
> L4: > 基于 Python + Playwright + 云端 AI API（OpenAI 兼容，默认 DeepSeek），已打包为独立 EXE，普通用户无需安装 Python / Node.js。
> L20: - **多模型系统**：`config/models.json` 配置多个 OpenAI 兼容模型（自定义 Endpoint / 模型名 / 能力 / 角色），按任务类型自动选择，支持不同模型切换；

## 星数曲线

```mermaid
xychart-beta
    title "MCDlu/SkyVision 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `f48e2701ef80` · [字段定义](../../DATASET.md)*
