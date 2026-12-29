# P-YI/OnBud

⭐ 13 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/P-YI/OnBud) · 个人维护

**macOS 本地 Spotlight 式框架：用设备端模型处理本地文件**

面向 Apple silicon Mac 用户的桌面启动器与本地代理：按 ⌥ Space 呼出面板，用系统内置的约 3B 设备端模型（经 FoundationModels/apfel）搜索、读取、运行与检查本地文件，所有命令和编辑须用户逐条批准。包含 13 个技能包（文件/代码/git/mac/安全等）、OCR 文档读取、九语言回复，可选插件接入 GitHub Copilot、Codex via OpenCode、SearXNG 搜索、MacTeX。通过 Homebrew cask 或 DMG 安装，需 macOS 26+ 且开启 Apple Intelligence。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认设备端运行，答案在本机计算，数据默认不出本机
- 13 个技能包带权限契约，每条命令与编辑须用户批准
- Spotlight 式启动器：⌥ Space 面板、聊天、菜单栏、Services 菜单
- 可选插件：Copilot 写码、Codex 经 OpenCode、SearXNG 搜索、MacTeX、远程 GPU 服务器

## 适用场景

- 向本地文件夹、论文 PDF、表格提问并获得引用
- 让 AI 总结未提交的 git 改动、生成提交信息与发布说明
- 自然语言执行 Mac 操作（音量、Wi-Fi、系统设置）且逐步批准
- 把训练命令发到自己的 GPU 服务器或 Slurm 集群上审批后运行

## 场景标签

`AI 助手` `文档问答` `OCR` · 领域:对话与助手

## 证据(README 行号)

> L1: OnBud — Spotlight-Style Local On-Device Framework for macOS
> L19: reader and a weak programmer. **OnBud** wraps it in code that does the searching, reading, running and
> L20: checking, and asks you before anything changes. Press **⌥ Space**, ask about a folder, a paper, a

## 星数曲线

```mermaid
xychart-beta
    title "P-YI/OnBud 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f46872b5a000` · [字段定义](../../DATASET.md)*
