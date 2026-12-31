# argszero/emrg

⭐ 16 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/argszero/emrg) · [官网](https://app.args.fun/emrg) · 组织维护 · 中文 README

**本地运行的自我进化编码 Agent：用户反馈驱动自动改进**

以递归自我改进（RSI）为特色的终端/桌面编码 Agent：读取文件、运行命令、修改代码，用户通过 /rant 提交反馈，进化周期据此编写修复、通过测试、经三轮独立审查后提交 PR。支持 Electron GUI 与 TUI 双入口、后台常驻 daemon（emrgd）、会话管理与记忆、MCP 服务器接入、三级沙箱、定时任务。状态保留在本地磁盘，仅模型调用走用户自有 API key；只改自身代码与提示词，不改模型权重。提供 macOS/Windows/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /rant 反馈经进化周期自动生成并通过测试的 PR
- Electron GUI 与 TUI 共享配置，后台 daemon 可随时重连
- MCP 服务器工具热接入（无需重启 daemon）
- 三级沙箱（read-only / workspace-write / danger-full-access）

## 适用场景

- 在终端用自然语言让 AI 读写文件、执行命令、改代码
- 把使用中的不满直接变成下一版的自动修复
- 通过 MCP 给 Agent 扩展自定义工具

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: EMRG is an experiment in *autonomous self-improvement*: an AI agent that helps you code — reading files, running co
> L87: **First time**: launch **EMRG** → the wizard sets your **API key / model** → start chatting. The TUI is ready too: 
> L97: **Run**: open a terminal, type `emrg`, press Enter — that's it. The installer puts `emrg` on your PATH (including W

## 星数曲线

```mermaid
xychart-beta
    title "argszero/emrg 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-02 15 → 2026-12-31 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0ca017a94186` · [字段定义](../../DATASET.md)*
