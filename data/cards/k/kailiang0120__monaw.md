# kailiang0120/monaw

⭐ 90 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/kailiang0120/monaw) · 个人维护

**Windows 桌面 AI 代理：文件、浏览器与应用任务的统一聊天入口**

基于 Electron + React 前端与本地 Python/FastAPI 后端的 Windows 桌面代理应用：读取编辑项目文件、运行 shell 命令、通过 Chrome 扩展自动化浏览器、用 pywinauto 操作 Windows 应用，支持 MCP 工具接入、任务调度、Telegram 远程下发与四种权限档位。数据（会话/记忆/密钥）本地存储，密钥用 Windows 数据保护加密。仅提供 Windows 10/11 x64 安装包，安装器未签名，无 macOS/Linux 版本。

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

- 文件/浏览器/桌面自动化三合一，带 AGENTS.md 工作区与 Git 变更审查回滚
- 三种模型连接方式：ChatGPT 账号登录、OpenAI API key、Google Gemini API key
- MCP 工具接入（stdio 与 Streamable HTTP）、任务调度、Telegram 远程任务
- Default/Full Access/Auto Review/Custom 四种权限档位与独立沙箱设置

## 适用场景

- 让代理整理和修改本地项目文件并审查 Git 变更
- 通过 Chrome 扩展自动化网页操作流程
- 把 Windows 桌面应用的重复操作交给代理执行
- 通过 Telegram 远程下发和接收任务结果

## 场景标签

`浏览器自动化` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Your AI assistant for files, browsers, and Windows apps.
> L36: Monaw runs on your PC. Chat history, settings, memory, and artifacts are stored locally; model requests go to your 
> L174: |Agent orchestration|A **custom Python runtime and turn loop** assemble prompts, call models, authorize actions, e

## 星数曲线

```mermaid
xychart-beta
    title "kailiang0120/monaw 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-04"]
    y-axis "stars" 81 --> 91
    line [83, 82, 84, 86, 87, 88, 89, 90, 90]
```

2026-11-01 83 → 2026-12-04 90（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `370c1ccb3f82` · [字段定义](../../DATASET.md)*
