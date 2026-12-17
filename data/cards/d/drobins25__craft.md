# drobins25/craft

⭐ 86 · Shell · MIT · 推送 2026-12-13 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**面向 Claude Code 用户的产品级编码工作流插件**

一个 Claude Code 插件，围绕产品开发流程组织 agent 工作：功能经规划、构建、测试的循环推进，代码库默认只读，需通过 story、fix、tweak 等通道才开放 Write/Edit 工具，Shell 命令不在门控范围。提供 /craft:annotate（在运行中的页面上钉注释驱动修改）、/craft:mockup（三轮候选页面选择）、决策记忆、笔记本跨会话记忆、QA 自动记录 bug 与 dashboard 等命令。通过 Claude 插件市场安装，运行依赖 Claude Code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Write Gate：Claude 的文件写入/编辑工具默认被阻断，按会话通道解锁
- /craft:annotate 在运行中的页面上钉注释，改动先落页面、批准后才进代码
- 决策记忆与 Taste Engine：将用户认可的设计决定带入后续构建
- Notebook 跨会话记录想法/待办/笔记，随工作自动闭环

## 适用场景

- 在浏览器里对着真实页面标注并驱动样式与功能调整
- 让功能开发经过规划-构建-测试的带检查点流程
- 把设计决定和偏好沉淀为可复用的项目记忆

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L27: Claude's Write and Edit tools stay gated until you open a channel: a planned story, an investigated fix, a live twe

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17"]
    y-axis "stars" 72 --> 87
    line [73, 74, 81, 85, 86, 86]
```

2026-11-18 73 → 2026-12-17 86（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d9097df6f3d3` · [字段定义](../../DATASET.md)*
