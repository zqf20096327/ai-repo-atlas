# marmikshah/atelier

⭐ 53 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/marmikshah/atelier) · [官网](https://marmikshah.github.io/atelier/) · 个人维护

**给 AI Agent 用的无头像素画与动画编辑工具**

离线、无图形界面的像素画编辑器，通过 CLI 命令或 MCP（Model Context Protocol）供终端工具与 AI Agent 调用，两种接口暴露同一套编辑工具。支持分层精灵与动画创建、像素检查，导出 PNG、spritesheet、GIF、APNG 与 TrueType 像素字体；`atelier apply` 可一次跨帧重复绘制并返回 contact sheet。安装脚本可自动注册到已装的 Claude Code/Codex，文档保存在本地 `~/.atelier`。README 声明代码 100% 由 AI 编写、未经逐行人工审查，版本处于 0.2，工具名与参数仍可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP 暴露编辑工具，可接入 Claude Code、Codex、Cursor 等客户端
- 支持分层精灵、动画创建与 PNG/spritesheet/GIF/APNG/像素字体导出
- 提供 CLI、Docker 容器、HTTP 服务器与源码构建多种运行方式
- recipe 以 JSON 行记录构建调用，CI 逐字节重放校验

## 适用场景

- 让编程 Agent 在游戏项目中直接生成精灵图与动画
- 在终端脚本中批量制作 spritesheet 和 GIF
- 通过 contact sheet 一次生成并预览多帧动画

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: Atelier is an offline, headless pixel-art editor for command-line tools and AI agents. Create layered sprites and an
> L5: Use it directly from a shell, or connect an agent such as Claude Code or Codex through MCP (Model Context Protocol).

## 星数曲线

```mermaid
xychart-beta
    title "marmikshah/atelier 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 49 --> 54
    line [50, 51, 52, 53]
```

2026-12-04 50 → 2026-12-07 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `5023e0fbd9f6` · [字段定义](../../DATASET.md)*
