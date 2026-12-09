# marmikshah/atelier

⭐ 88 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/marmikshah/atelier) · [官网](https://marmikshah.github.io/atelier/) · 个人维护

**供 AI Agent 通过 MCP 调用的无头像素画编辑器**

离线、无头（headless）的命令行像素画编辑工具，支持分层精灵与动画制作、像素检查，并导出 PNG、spritesheet、GIF、APNG 与 TrueType 像素字体。可通过 shell 直接使用，也可作为 MCP 服务器接入 Claude Code、Codex、Cursor 等 agent 客户端，两种接口暴露同一套编辑工具。安装脚本会自动注册到已安装的 agent；另支持 Docker、HTTP 服务器与源码编译（需 Rust 1.98+）。文档本地存储，文档格式带版本且原子提交。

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

- 作为 MCP 服务器接入 Claude Code/Codex/Cursor，与 CLI 共享同一套工具
- 导出 PNG、spritesheet、GIF、APNG 与 TrueType 像素字体
- 编辑操作带日志与原子提交，损坏文档拒绝写入
- CI 重放 showcase 配方并要求按字节复现 GIF

## 适用场景

- 让 coding agent 为游戏绘制 32×32 动画精灵并保存为 GIF
- 在终端直接用命令创建、绘制、保存像素图
- 在 CI 中按配方确定性重建美术资源

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Atelier is an offline, headless pixel-art editor for command-line tools and AI agents. Create layered sprites and an
> L5: Use it directly from a shell, or connect an agent such as Claude Code or Codex through MCP (Model Context Protocol).

## 星数曲线

```mermaid
xychart-beta
    title "marmikshah/atelier 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 47 --> 91
    line [50, 51, 52, 53, 88]
```

2026-12-04 50 → 2026-12-09 88（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e4ae7bdaa26d` · [字段定义](../../DATASET.md)*
