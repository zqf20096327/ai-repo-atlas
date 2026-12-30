# gary23w/agent-garrett

⭐ 127 · Zig · MIT · 推送 2026-12-29 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**桌面 AI agent 应用：本地执行工具，云端托管推理**

单程序 `garrett` 同时启动本地服务器与桌面窗口。聊天可执行 shell 命令与 Python、读写工作目录文件、抓取网页；支持定时任务、多 agent 协作（swarms，需 Max 计划）、蓝队防御提示词与浏览器扩展驱动后台标签页。桌面聊天默认使用托管推理并消耗订阅额度；`garrett private` 可改接用户自建的本地推理服务器并跳过登录。Windows/macOS/Linux/移动 Web 均有安装途径。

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

- 聊天中本地执行 shell 命令、Python 与文件读写
- 定时任务与多 agent 协作（swarms，需 Max 计划）
- `garrett private` 模式接入自建本地推理服务器，跳过登录与托管回退
- 可选浏览器扩展让应用在用户自己的浏览器中驱动一个后台标签页

## 适用场景

- 让 agent 在本机代为运行命令、处理文件与抓取网页
- 按计划定时执行提示词任务
- 用预置蓝队提示词演练钓鱼邮件与攻击场景防御
- 通过本地推理服务器在不上传账号数据的情况下使用

## 场景标签

`多智能体` `网络安全` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L43: - **Desktop chat uses hosted inference.** Requests count against your allowance and credits.
> L8: - **Local text** runs with `garrett private --port 8080 --model LOCAL_MODEL`. Supply the port and model

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 118 --> 128
    line [119, 121, 122, 123, 124, 125, 126, 125, 126, 127, 127]
```

2026-12-13 119 → 2026-12-30 127（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `a2beaacffc33` · [字段定义](../../DATASET.md)*
