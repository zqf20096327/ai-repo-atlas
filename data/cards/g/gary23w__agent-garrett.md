# gary23w/agent-garrett

⭐ 128 · Zig · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gary23w/agent-garrett) · [官网](https://agent.garrettstimpson.ca) · 个人维护

**本地运行工具的桌面 agent 应用，支持聊天、定时任务与多 agent 协作**

一个桌面程序（单二进制 garrett，内置本地服务器与窗口），提供可执行操作的聊天：运行 shell 命令与 Python、读写工作目录文件、抓取网页，并支持定时任务、多 agent 协作（swarms，需 Max plan）、蓝队防御提示词、浏览器扩展联动后台标签页。默认使用官方托管账户模型（按额度与积分计费）；也提供本地模式，可接入用户自有的推理服务器，并提供 Tor 私密登录路径。工具在本地执行，工具结果可发送给模型。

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

- 聊天可执行本地工具：shell、Python、文件读写、网页抓取
- 本地模式支持自有推理服务器与模型，无需托管账户
- swarms 多 agent 协作与定时任务
- 提供 Tor 私密登录与一次性回复验证流程

## 适用场景

- 让 agent 在本机执行命令、编辑文件、抓取网页
- 按计划定时运行提示词任务
- 蓝队场景下使用防御类提示词处理攻击与钓鱼邮件
- 通过自有本地模型服务器进行私密对话

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: The Agent Garrett desktop app runs tools on your computer. By default, chats, scheduled tasks and
> L21: - **Chat.** A chat that can act: it runs shell commands and Python, reads and writes files in its
> L44: - **Local mode** lets you use your own model server or provider without a Garrett account. Choose

## 星数曲线

```mermaid
xychart-beta
    title "gary23w/agent-garrett 星数(近 12 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 118 --> 129
    line [119, 121, 122, 123, 124, 125, 126, 125, 126, 127, 128, 128]
```

2026-12-13 119 → 2027-01-02 128（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `bb6add8f944f` · [字段定义](../../DATASET.md)*
