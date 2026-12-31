# AH64-dll/OrcaEdit

⭐ 64 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AH64-dll/OrcaEdit) · [官网](https://ah64-dll.github.io/OrcaEdit/) · 个人维护

**本地 MCP 服务器驱动的 AI 视频编辑器，Linux/Windows 可用**

桌面视频编辑器，桌面窗口与时间线基于 Rune，编辑引擎通过私有标准输入输出本地运行，不开启 Web 服务或浏览器界面。功能覆盖媒体导入、转录、编辑图谱（SQLite 存储）、MLT/FFmpeg 渲染导出与 QC 验证。AI 部分通过 MCP 服务器连接 agent 宿主（提供 Codex TOML、OpenCode JSON 等配置），agent 可读取项目笔记与历史并提交带标签的修改提案，用户在编辑器内审批；连接本身不能自行运行脚本或渲染。Linux 支持预编译与源码构建，Windows 提供安装包与 zip。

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

- 以本地 MCP 服务器形式向 agent 宿主暴露编辑能力，修改需人工审批
- 实时预览最高 1080p NV12，支持 brightness/curves 等效果与多轨时间线
- 导出自动使用 NVDEC/NVENC 硬件编解码，失败回退到捆绑 FFmpeg 或 CPU
- 编辑引擎本地运行，不启动 Web 服务、浏览器页或 webview

## 适用场景

- 在 Linux/Windows 桌面上剪辑多轨视频并导出验证过的 MP4
- 让 agent 读取项目笔记与媒体样本后提交编辑提案，人工审批应用
- 通过 Mark for AI 保存带时间戳的剪辑指令供 agent 参考

## 场景标签

 · 领域:视频编辑/桌面工具

## 证据(README 行号)

> L17: ## Work with an agent
> L19: Open **Guide & review** in Aero or **Agent** in Minimal. Copy the Codex TOML, OpenCode JSON or generic MCP JSON int
> L21: **Mark for AI** saves a timestamped instruction. In Aero, **Skills & project memory** opens persistent project guid

## 星数曲线

```mermaid
xychart-beta
    title "AH64-dll/OrcaEdit 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 63 --> 65
    line [64, 64]
```

2026-12-30 64 → 2026-12-31 64（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f30cdddedc84` · [字段定义](../../DATASET.md)*
