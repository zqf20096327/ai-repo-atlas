# zidniryi/lembar

⭐ 22 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/zidniryi/lembar) · [官网](https://zidniryi.my.id/lembar) · 个人维护

**本地优先的 Markdown 笔记编辑器，支持 wiki 链接、图谱与 MCP 供 AI 只读访问**

用 Tauri 2、React、CodeMirror 6 与 Rust 构建的本地优先 Markdown 编辑器与笔记应用，覆盖 macOS、Windows、Linux 与 Android。核心功能包括 [[wiki]] 链接驱动的图谱视图、命令面板、全文搜索、HTML/PDF 导出、多主题与快捷键体系。AI 集成方式为：应用充当 MCP 服务器，以只读方式让 Claude Code 等 agent 检索并跟随笔记间的链接，并提供「Export for AI」把文档及其链接笔记导出为模型可区分的形式；agent 只能访问已在应用中打开的文件且不可修改。安装包未经代码签名，首次启动需系统例外放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP 服务器，agent 以只读方式检索笔记链接上下文
- [[wiki]] 链接生成图谱视图，支持缩放与点击跳转
- 安装包体积小（Windows x64 0.1.0 版为 2.9 MB）
- 原子写入、SQLite 草稿与外部修改冲突提示等数据保护机制

## 适用场景

- 本地管理 Markdown 笔记库并用图谱查看笔记关联
- 让 Claude Code 等 agent 通过 MCP 只读检索我的笔记
- 在手机和桌面之间使用同一套 Markdown 文件

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L8:  A calm, local-first reader and editor built with Tauri 2, React, TypeScript, CodeMirror 6 and Rust.
> L37:  🤖 AI ready Agents search and follow your linked notes over MCP, read only. How it works
> L113: Lembar is also an MCP server. Open the **AI** dialog and copy the command, for Claude Code:

## 星数曲线

```mermaid
xychart-beta
    title "zidniryi/lembar 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 18 --> 23
    line [19, 22, 22]
```

2026-12-27 19 → 2026-12-31 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5774b94c2941` · [字段定义](../../DATASET.md)*
