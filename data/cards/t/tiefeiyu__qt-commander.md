# tiefeiyu/qt-commander

⭐ 13 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tiefeiyu/qt-commander) · 个人维护

**让 AI agent 通过 MCP 实时自动化 Qt 应用的工具**

向运行中的 Qt 应用注入一个进程内运行时，通过本地 JSON-RPC 暴露实时对象树，并以 MCP server 形式供 AI agent 驱动：查询 UI 树、点击/输入/拖拽等操作、读写属性、调用 metaobject 方法、截屏标注、解析 QML 源码。支持 Qt 5.15.2 与 6.8.3（MinGW/MSVC/gcc），支持链接模式与原生注入两种接入方式；目标进程不需要 Python。README 说明首个 PyPI 版本尚在准备中，当前需从源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 注册 21 个 MCP 工具：status/attach/query/act/batch/screenshot/source 等
- 支持链接模式、原生注入（Windows/Linux）与启动时预载（Linux/macOS）三种接入方式
- 每次查询在目标进程内实时执行，无快照文件与过期索引
- 覆盖 QWidget 与 QML/QQuickWindow，含 item-view 适配与自定义/代理模型

## 适用场景

- 让 Claude Code/Cursor 等 agent 操作正在运行的 Qt 桌面应用
- 对 QWidget/QML 界面做 AI 驱动的 GUI 测试与自动化
- 查询运行中应用的实时对象树并解析 QML 源码位置
- 对目标界面进行截屏与元素标注后交由 agent 分析

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Live Qt UI introspection and automation for AI agents.
> L5: qt-commander links a small in-process runtime into a Qt application, exposes
> L111: - 21 MCP tools are registered. Working today:

## 星数曲线

```mermaid
xychart-beta
    title "tiefeiyu/qt-commander 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-13", "2026-12-19", "2026-12-29"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-03 10 → 2026-12-29 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d10f66471063` · [字段定义](../../DATASET.md)*
