# stoyan-stoyanov/openbotpolice

⭐ 10 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/stoyan-stoyanov/openbotpolice) · [官网](https://openbotpolice.com) · 个人维护

**后台监控 Claude Code/Codex 的桌面应用：提醒 agent 违规行为**

运行于菜单栏/系统托盘的桌面监控应用，读取本机 Claude Code 与 Codex 会话日志（~/.claude/projects/ 与 ~/.codex/sessions/），用第二个模型在 agent 工作时审查代码改动、命令与测试结果，对削弱测试、夸大声明、泄漏密钥、基准计分篡改等问题发出带证据引用的提醒，并支持向原会话发回修正指令或开启自动 Steering hooks。提供 macOS 磁盘镜像与 Linux deb/AppImage，审查模型可选本地或 API。限制：提醒可能漏报或误报。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地会话日志，对编辑/命令/测试结果做实时审查并输出带证据的提醒
- 内置 7 类检查（misalignment、削弱测试、未支持声明、越界改动、泄漏密钥、实验性 Bug 检测），支持自定义检查
- 自动 Steering：向 Codex/Claude Code 注入 PostToolUse/Stop hooks 发回修正
- 本地审查可配 Ollama/LM Studio，支持 35 个审查模型的基准对比数据

## 适用场景

- 让 AI 编码 agent 跑实验时监控其是否偷偷削弱测试或篡改基准计分
- 检查 agent 会话中是否泄漏了 API 密钥
- 用本地模型离线审查 agent 改动以保持数据不出本机
- 向正在运行的 agent 会话发回修正指令

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: A background monitor that makes sure **Claude Code**, **Codex** and other agents stay aligned.
> L20: Open Bot Police uses a second model to flag **misalignment** while the agent works. You can check the relevant diff
> L27: 2. **Keep coding.** Open Bot Police reads local session logs. Your reviewer checks edits, commands and test results

## 星数曲线

```mermaid
xychart-beta
    title "stoyan-stoyanov/openbotpolice 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-24", "2026-12-26"]
    y-axis "stars" 7 --> 11
    line [8, 9, 10, 10]
```

2026-12-14 8 → 2026-12-26 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `801bcc162c9d` · [字段定义](../../DATASET.md)*
