# spingras/hue-md

⭐ 3 · JavaScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/spingras/hue-md) · [官网](https://spingras.github.io/hue-md/) · 个人维护

**供开发者的 Markdown 状态扩展语法，AI 代理输出可读**

Hue MD 在 Markdown 中加入颜色跨度、diff 跨度、按键帽、进度条、多状态任务与边框盒等结构，源文件仍为纯文本，可在编辑器、终端和 AI 代理输出中阅读。提供 CLI（view/slides/downgrade/html）、markdown-it 解析器库及 VS Code、Cursor、Neovim、Obsidian、Claude Code 插件等十余个平台端口。通过 agents/hue.md 指令文件可让 AI 代理写出合法语法；解析器通过 652 项 CommonMark 0.31.2 测试，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯文本源码支持状态跨度、进度条、diff 跨度与五种边框盒
- 提供 CLI 的 view/slides/downgrade/html 四个子命令，downgrade 转 GitHub alerts
- 提供 agents/hue.md 指令片段教任意 AI 代理 Hue 语法
- 多平台端口：VS Code、Neovim、Obsidian、Notepad++、Claude Code 插件等

## 适用场景

- 让 AI 代理输出的状态报告和计划在终端中带颜色与状态标记可读
- 在 README 中直观展示构建状态、警告与进度
- 用终端播放 Markdown 幻灯片
- 将 .hue.md 降级为 GitHub 兼容的 alerts Markdown

## 场景标签

 · 领域:开发工具/文档格式

## 证据(README 行号)

> L5: Hue MD adds color spans, diff spans, key caps, progress bars, multi-state tasks and boxes to Markdown. The source st
> L83: Agent output is read twice: as raw text in a terminal or diff, and as a rendered page. Hue reads well in both, so i

## 星数曲线

```mermaid
xychart-beta
    title "spingras/hue-md 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `20d8bed6bf33` · [字段定义](../../DATASET.md)*
