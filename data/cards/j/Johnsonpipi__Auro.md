# Johnsonpipi/Auro

⭐ 56 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Johnsonpipi/Auro) · [官网](https://johnsonpipi.github.io/Auro/) · 个人维护 · 中文 README

**会议记录转可编辑 PPTX 并带防录屏提词器的本地桌面应用**

Electron 本地优先桌面应用，把会议记录、项目知识库、AI 幻灯片生成、排练与现场演示整合到一个工作区：录制/导入会议生成纪并与用户确认后写入项目知识库；内置 agent 或已登录的 Codex/Claude Code/Antigravity CLI 逐页生成 1920×1080 可编辑 PPTX；支持按时间预算排练、提词器防捕获分享、8 个内置话术 playbook 与 8 套设计模板。提供 macOS DMG 与 Windows EXE 安装包，可从源码运行；Mac 应用为 ad hoc 签名未公证，Windows 安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 agent 或本地 Codex/Claude Code/Antigravity CLI 生成逐页可编辑 PPTX
- 会议录制→纪要→确认写入项目知识库的流程，知识库供幻灯片 agent 复用
- 按时间预算的排练：拆分每页时长、提示卡与超时跳过建议
- 提词器与迷你控制器默认防屏幕捕获，含 PowerPoint 同步

## 适用场景

- 把会议录音整理成可编辑的演示文稿并排练
- 演示或路演时用防捕获提词器共享屏幕
- 为不同类型汇报切换内置话术 playbook 与模板

## 场景标签

`知识库管理` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: Auro is a local-first desktop app that brings meeting notes, project knowledge, AI slide creation (built-in agent or
> L22: - **Build the deck with an agent**: describe the talk, drop in documents or an old `.pptx`, and get a 1920×1080 dec
> L37: |**Models & BYOK**|Built-in agent (Gemini, OpenAI-compatible, DeepSeek, Ollama) + local **Claude Code**, **Codex** 

## 星数曲线

```mermaid
xychart-beta
    title "Johnsonpipi/Auro 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 48 --> 50
    line [49, 49]
```

2027-01-01 49 → 2027-01-02 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `afac06a021c5` · [字段定义](../../DATASET.md)*
