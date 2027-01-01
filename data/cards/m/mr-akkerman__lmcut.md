# mr-akkerman/lmcut

⭐ 3 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mr-akkerman/lmcut) · 个人维护

**内置 MCP 服务器的桌面视频剪辑软件，由 AI agent 执行剪辑**

一款 macOS（Apple Silicon）桌面非线性编辑器，内置本地 MCP 服务器，暴露约百个剪辑工具（放置、修剪、分割、关键帧、字幕、混音、导出等），供 Claude Code、Codex 等任意 MCP 客户端驱动剪辑。用户以 brief 形式下达指令，agent 的每次修改进入待审列表，可一键批准或回退，并作为撤销历史的一步。软件本身也是完整编辑器：时间线、关键帧、滤镜、字幕、基于角色的混音器、硬件加速导出均可手动操作。项目为磁盘上的文件夹，本地优先，无账号。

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

- 内置 MCP 服务器，暴露约百个剪辑工具供 agent 调用
- 每次 agent 修改可对比、批准或一键回退，作为单一撤销步骤
- 字幕支持 whisper.cpp、FunASR 本地转录引擎
- Motif 功能以网页（HTML/CSS/SVG/WebGL）编写动画图形并逐帧渲染

## 适用场景

- 通过对话让 agent 剪辑访谈视频并逐条审核修改
- 手动剪辑之外用 agent 批量调色、加字幕或生成动态标题
- 本地转录生成可编辑字幕层并导出 SRT/VTT

## 场景标签

`语音识别` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L28: editor itself is the tool surface. A local MCP server exposes about a hundred editing tools (place, trim,
> L40: - **Local-first.** Projects are folders on your disk. No account, no model weights in the installer, and
> L176:  It is signed and notarized by Apple, so it opens like any other Mac app. LMCut needs macOS 13 or later

## 星数曲线

```mermaid
xychart-beta
    title "mr-akkerman/lmcut 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `3ed8d5757fa2` · [字段定义](../../DATASET.md)*
