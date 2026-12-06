# kailiang0120/monaw

⭐ 90 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/kailiang0120/monaw) · 个人维护

**开源 Windows 桌面 AI 助手：文件、浏览器与桌面任务自动化**

基于 Electron+React+Python 后端的 Windows 桌面 Agent，用户通过聊天界面让模型读写项目文件、执行 shell 命令、经 Chrome 扩展自动化浏览器，并通过 Windows UI Automation 操控桌面应用；成功工作流可编译为 playbook 并在权限校验下重放。支持工作区隔离、全局/工作区两级记忆、MCP 工具接入、任务调度与 Telegram 远程提交。数据默认存于本地 %USERPROFILE%\.monaw，提供四种权限模式与沙箱设置。仅提供 Windows 10/11 x64 版本，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台工作流与 playbook 重放：无焦点 Chrome 窗口与 UI Automation 控件，Phantom Live View 查看运行帧
- 四种权限模式（Default/Full Access/Auto Review/Custom）与独立沙箱设置
- MCP 工具接入（stdio 与 Streamable HTTP）、任务调度、Telegram 远程任务
- 本地数据存储于 %USERPROFILE%\.monaw，密钥经 Windows 数据保护加密

## 适用场景

- 让 AI 助手读写项目文件、执行 shell 命令并审查 Git 变更
- 通过 Chrome 扩展与 Windows UI Automation 自动化日常浏览器和桌面操作
- 把验证过的工作流保存为 playbook 定时或重复执行
- 通过 Telegram 远程向桌面助手提交任务

## 场景标签

`AI 助手` `浏览器自动化` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Your AI assistant for files, browsers, and Windows apps.
> L27: Monaw can open an unfocused Chrome window for a task and use Windows UI Automation controls without moving the poin
> L44: Monaw runs on your PC. Chat history, settings, memory, and artifacts are stored locally; model requests go to your 

## 星数曲线

```mermaid
xychart-beta
    title "kailiang0120/monaw 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-06"]
    y-axis "stars" 81 --> 91
    line [82, 84, 86, 87, 88, 89, 90, 90]
```

2026-11-06 82 → 2026-12-06 90（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `5cca572e4b46` · [字段定义](../../DATASET.md)*
