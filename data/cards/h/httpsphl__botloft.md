# httpsphl/botloft

⭐ 17 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/httpsphl/botloft) · [官网](https://github.com/httpsphl/botloft/releases/latest) · 组织维护

**在自己电脑上常驻运行并编排多个 AI agent 的桌面应用**

基于 Rust 与 Tauri 的桌面应用，在用户本机后台运行一组 AI agent，每个 agent 可选择运行在 Claude Code、Antigravity 或 Codex 引擎上，使用用户自己的账号与订阅。每个 agent 有独立文件夹、记忆与对话，agent 之间可互发消息与任务（保存并重试），支持定时例程、手机端审批、动作前确认卡片、任务计划预览与记忆版本回退。Windows 提供安装包，Linux 与 macOS 为预览版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一 crew 内混合运行 Claude Code、Antigravity、Codex 引擎（后两者为实验性）
- agent 间消息与任务传递，失败前保存并重试
- 命令、文件编辑、打开网站前经确认卡片批准，可从手机端审批
- 定时例程、后台常驻服务、agent 记忆按日期逐行保存并支持 Undo

## 适用场景

- 让多个 AI agent 在本机分工协作并互相交接任务
- 设置定时例程让 agent 在无人值守时持续工作
- 通过手机远程批准或回复 agent 的请求

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L28: Botloft keeps a crew of agents running on your computer, each on the AI you choose:
> L90: - **No middleman.** Agents run on the Claude Code, Antigravity or Codex you already use, on your own
> L83: - **Light.** A 20 MB installer on Windows (13 MB on macOS), built with Rust and Tauri: one small

## 星数曲线

```mermaid
xychart-beta
    title "httpsphl/botloft 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-04 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f4feba4e2492` · [字段定义](../../DATASET.md)*
