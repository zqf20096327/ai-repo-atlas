# carbongotfound/hench

⭐ 4 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/carbongotfound/hench) · 个人维护

**在本地电脑上执行实际任务的 AI bot 团队桌面应用**

一个 Mac/Windows 桌面应用，内置 8 个分工不同的 AI bot（日常调度、检索溯源、代码读写执行、写作、文件清理、表格核对、讲解、创意），用户下达任务后 bot 在本机执行：操作文件、运行命令、操控屏幕上的应用、定时例程与监控文件/网页变化。模型接入 Claude/ChatGPT 订阅、API key 或本地模型。支持多机互联（经 Tailscale/NordVPN Meshnet），数据与记忆存本机，无官方服务器与账号。Windows 提供安装包，Mac 提供 shell 安装脚本，可从源码构建（需 Go 1.27+、makensis、swiftc）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个分工 bot：调度、检索溯源、代码执行、写作、清理、表格、讲解、创意
- 操控本机应用：模拟鼠标键盘操作，用户接管鼠标时自动等待
- 例程与监控：定时任务及页面/文件变化时提醒
- 多机组网互联，数据存本机，无 Hench 服务器与账号

## 适用场景

- 让 bot 整理 Downloads 文件夹等本地文件任务
- 定时例程如工作日早上汇报待办事项
- 让 bot 操作 Gmail/GitHub/Notion 等应用完成流程
- 多台电脑共享同一组 bot 与聊天记录

## 场景标签

`AI 助手` `编码 Agent` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Hench is a small desktop app with a crew of AI bots in it. You tell one what you need, it does the work on your own 
> L61: - **Real work on your computer.** Files, commands, documents, spreadsheets, web research.
> L87: Chats, memory, routines and files sit in a folder on your computer, and keys are locked with your Windows account o

## 星数曲线

```mermaid
xychart-beta
    title "carbongotfound/hench 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-30 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `e3048394ec65` · [字段定义](../../DATASET.md)*
