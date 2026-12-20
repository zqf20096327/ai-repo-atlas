# liuhongran626/F2AX

⭐ 121 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/liuhongran626/F2AX) · [官网](https://liuhongran626.github.io/F2AX/?lang=zh) · 个人维护 · 中文 README

**把 Figma 设计稿转成 Android XML 布局的命令行 Skill**

一个可从命令行运行、也可作为 Codex Skill 安装的转换工具：读取 Figma 导出的节点 JSON，默认用本地规则匹配生成可编辑的 Android View XML 布局，并优先复用目标 Android 工程中已有的控件与样式；加入 --ai 参数后可接入大模型做控件选择与属性映射。自带 Figma 桌面端导出插件，生成报告记录实际写入的控件与警告。仅支持 View XML，纯 Compose 工程不支持组件复用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地规则匹配免 Key 运行，--ai 才调用大模型
- 优先复用 Android 工程已有控件与样式
- 自带 Figma 桌面端导出插件，离线导出选区 JSON
- report.json 记录 bindings 与 warnings 供人工核对

## 适用场景

- 把 Figma 画框转成可并入工程的 Android 布局 XML
- 在 Codex 会话中用 Skill 直接生成布局并复用现有组件
- 在两个工程间比较同一设计稿生成的不同控件方案

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: 把 Figma 选区转成可编辑的 **Android XML 布局初稿**，优先复用你工程里已有的控件和样式。F2AX 是一个可从命令行运行的 Skill。默认在本地匹配，也可接入大模型选择控件、映射属性。
> L44: 加入 `--ai` 后才会调用模型。下面的样例让模型在工程中的「加入书架」和「移出书架」之间，为设计稿上的「放入书架」选择控件。
> L92: - **界面**　生成 Android View XML，支持文字、基础形状、图片与常见布局。纯 Compose 工程暂不支持组件复用或 Compose 代码生成。复杂蒙版、渐变、动态列表和运行时状态需人工检查。

## 星数曲线

```mermaid
xychart-beta
    title "liuhongran626/F2AX 星数(近 9 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 9 --> 131
    line [19, 31, 45, 62, 85, 99, 112, 120, 121]
```

2026-12-12 19 → 2026-12-20 121（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `be6d59a621a4` · [字段定义](../../DATASET.md)*
