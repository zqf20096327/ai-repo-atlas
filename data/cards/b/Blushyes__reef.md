# Blushyes/reef

⭐ 83 · Rust · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/Blushyes/reef) · [官网](https://blushyes.github.io/reef-site) · 个人维护 · 中文 README

**面向 AI 编码时代的精简终端工作台：浏览、审查与交付代码**

单一 Rust 二进制的终端工作台，提供文件树与只读预览、语法高亮、内联图片、视频预览、SQLite 浏览、基于 ripgrep 的内容搜索、Git 状态与暂存/推送操作、提交 DAG 图与并排 diff。支持通过 SSH 远程使用，自动部署 reef-agent 守护进程，本地与远端功能对等。无编辑器与自动补全，定位是配合用户自选的 AI 编码工具完成代码审查与交付。当前为 Alpha 阶段，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 单二进制终端工作台：文件预览、SQLite 浏览、Git 操作与提交图
- SSH 远程模式自动部署 reef-agent，本地远端功能对等
- ripgrep 驱动的内容搜索，gitignore 感知
- 电子表格预览（.xlsx/.ods 等，限 10 MiB）

## 适用场景

- 在终端中审查 AI 生成的代码 diff 并提交
- 通过 SSH 在远程服务器上浏览文件与操作 Git
- 快速查看 SQLite 数据库与电子表格内容

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L10: A single-binary terminal workbench for browsing, reviewing, and shipping — locally or over SSH. No editor, no autoc
> L5: When AI writes your code, 90% of an IDE becomes dead weight. Reef is the other 10%.
> L67: Alpha. Single Rust binary, no plugins. Local and remote are feature-parity.

## 星数曲线

```mermaid
xychart-beta
    title "Blushyes/reef 星数(近 5 点)"
    x-axis ["2026-11-16", "2026-11-20", "2026-11-25", "2026-12-12", "2026-12-15"]
    y-axis "stars" 82 --> 85
    line [84, 83, 84, 83, 83]
```

2026-11-16 84 → 2026-12-15 83（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `37b810e5f683` · [字段定义](../../DATASET.md)*
