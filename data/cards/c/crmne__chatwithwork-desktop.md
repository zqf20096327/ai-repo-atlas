# crmne/chatwithwork-desktop

⭐ 12 · Rust · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/crmne/chatwithwork-desktop) · [官网](https://chatwithwork.com) · 组织维护

**让 Chat with Work 的聊天与机器人读写本地文件、跑命令的桌面端**

Chat with Work 的桌面客户端，覆盖 Mac/Windows/Linux：授权云端的聊天与机器人读取本地文件、在获批后修改文件或运行命令，每个操作默认逐项审批。支持扫描纸质文件交给机器人归档、把本机借给运行 Claude Code/Codex 等的编码机器人、用自己的浏览器执行页面操作、文件夹共享与沙箱命令、系统打印，并提供独立窗口与 `cww tui` 终端界面。安全机制包括秘钥文件屏蔽、替换内容进回收站、仅出站连接与本地日志。GPL-3.0 许可，名称与logo为商标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个文件修改与命令默认逐项审批，被替换内容进回收站
- 命令在仅限共享文件夹、断网、限 CPU/时间的沙箱中运行
- 支持扫描归档、浏览器操作、打印、终端 TUI 等多种本地能力
- 仅出站连接且所有请求写入本地日志（cww log -f）

## 适用场景

- 让云端机器人帮我扫描信件并自动归档
- 把自己的电脑借给编码机器人在本地项目上干活
- 在共享文件夹里让聊天读取和修改文档，改动需我批准
- 在沙箱里运行测试和构建，不波及其他目录

## 场景标签

`编码 Agent` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Lets Chat with Work's chats and bots work on your computer, as you allow: they read, and change files or run command
> L17: Lend your computer to a coding bot that runs Claude Code, Codex, OpenCode, Gemini CLI or pi with your own sign-in, 

## 星数曲线

```mermaid
xychart-beta
    title "crmne/chatwithwork-desktop 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 11, 12, 12]
```

2026-12-03 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `028c49e0440f` · [字段定义](../../DATASET.md)*
