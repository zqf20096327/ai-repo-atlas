# ZSeven-W/openpencil

⭐ 7,619 · Rust · MIT · 推送 2026-12-12 · [GitHub](https://github.com/ZSeven-W/openpencil) · [官网](https://op.zseven.tech) · 个人维护 · 中文 README

**给设计师/开发者的 AI 生成式矢量设计工具：提示词直接生成画布 UI**

开源矢量设计工具，核心流程为自然语言描述→画布实时流式生成 UI，支持选中元素后对话式修改与截图参考输入。编排器将复杂页面拆解为空间子任务，由多个 Agent 并行生成各区块。`.op` 文件为 JSON 格式，可 Git 版本管理与 diff，支持导出 React/Tailwind、Vue、Flutter、SwiftUI 等多平台代码。提供 Web 应用与 macOS/Windows/Linux 桌面端，内置 MCP Server 供外部 CLI Agent 读写 `.op` 文件。桌面端源码构建需 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Prompt→Canvas：自然语言实时流式生成与对话式修改设计
- Concurrent Agent Teams 并行分区生成复杂页面
- 多模型自适应：按模型能力档位调整 prompt 与 thinking 配置
- 内置 MCP Server（op-mcp），支持一键接入多款 CLI Agent

## 适用场景

- 用自然语言快速把页面描述生成可编辑的矢量 UI 设计
- 把 `.op` 设计文件导出为 React/Vue/Flutter 等前端代码
- 通过 MCP 让终端里的 coding agent 自动化读取和修改设计文件
- 通过配对码进行多人实时协作设计

## 场景标签

 · 领域:设计/创意工具

## 证据(README 行号)

> L27: Describe any UI in natural language. Watch it appear on the infinite canvas in real-time with streaming animation. 
> L243: - **Text-to-design** — describe a page, get it generated on canvas in real-time with SSE streaming animation

## 星数曲线

```mermaid
xychart-beta
    title "ZSeven-W/openpencil 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 7220 --> 7647
    line [7255, 7263, 7280, 7295, 7305, 7312, 7317, 7339, 7366, 7379, 7388, 7396, 7403, 7409, 7418, 7431, 7443, 7444, 7449, 7469, 7521, 7529, 7560, 7576, 7602, 7612]
```

2026-11-17 7,255 → 2026-12-16 7,612（+357）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1b20c439b8cc` · [字段定义](../../DATASET.md)*
