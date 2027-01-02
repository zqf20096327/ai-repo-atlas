# rorkai/rork-markdown

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rorkai/rork-markdown) · 组织维护

**为流式 AI 回复提供 iOS/Android 原生 Markdown 渲染**

面向聊天应用的 Swift/Rust 库：由 Rust 核心逐段解析增量到达的 Markdown 文本，输出块级补丁，iOS 用 TextKit 2 只更新变化部分，避免已显示文本跳动。支持 CommonMark 与 GFM（表格、任务列表、删除线、自动链接），代码块带语言标签、复制按钮与语法高亮，长代码块可在主线程外滚动，数学公式排版为设计目标。尚未发布版本，Android 支持在计划中，超长文档回退为纯文本显示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Rust 核心 + 增量补丁机制，更新成本随新增文本而非全文档增长
- CommonMark 与 GFM（表格/任务列表/删除线/裸链接）解析
- 代码块语法高亮、复制按钮、自定义渲染视图
- 文本保持平台原生选择、Dynamic Type 与无障碍能力

## 适用场景

- 在聊天应用中流式渲染 AI 逐字回复
- 需要原生文本选择与 Dynamic Type 的 Markdown 展示
- 渲染包含数千行代码块的 AI 回答

## 场景标签

 · 领域:移动端 UI 组件

## 证据(README 行号)

> L4: For chat apps that show replies a few characters at a time.
> L16: Chat apps show an AI reply a few characters at a time. Rendering that text as native Markdown while it arrives is h
> L22: The library is in early development, and nothing is released yet. The first step checks that the design holds up on

## 星数曲线

```mermaid
xychart-beta
    title "rorkai/rork-markdown 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-18 4 → 2027-01-02 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0c31b8042a6e` · [字段定义](../../DATASET.md)*
