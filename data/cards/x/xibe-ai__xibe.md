# xibe-ai/xibe

⭐ 582 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xibe-ai/xibe) · [官网](https://xibe.ai) · 组织维护

**终端里的 AI 结对编程代理工具：单二进制、多模型接入**

用 C++26 编写、以单个静态二进制分发的终端 agent harness：模型决定做什么，工具调用、沙箱执行、上下文管理与界面由 harness 承担。内置 read/edit/shell/git/test 等 19 个工具、系统级沙箱（seccomp/seatbelt/AppContainer）、本地检索引擎与 Smart Mode 分层路由。支持订阅登录（Claude Pro/Max、ChatGPT、GitHub Copilot、Kimi）、十余家 API key 供应商及本地 Ollama，可作 MCP server 或经 ACP 接入 Zed/JetBrains。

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

- 单个静态二进制分发，Linux/macOS/Windows，启动毫秒级、无 Node/Python 依赖
- 默认沙箱：凭据文件遮蔽、文件工具限制工作区、网络经代理过滤 LAN 与云元数据
- Smart Mode 由旗舰模型规划、低价模型执行，支持会话间学习仓库
- 脚本/CI 模式：--json、--read-only --no-network、Claude Code headless 格式兼容输出

## 适用场景

- 在终端里让 AI 代理阅读代码库、修复失败测试并运行验证
- 用已有订阅计划（Claude/ChatGPT/Copilot/Kimi）接入编码代理而无需另购 API key
- 在无外网服务器上经 SSH 中继运行代理会话
- 在 CI 中以只读无网络模式运行不可信代码修复任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An agent harness for your terminal.** Ready to type in 47 ms, 21 MB of memory while idle.
> L35: The model decides what to do; the **harness** is everything around it: the tools it can call, the
> L115: ### A full tool suite

## 星数曲线

```mermaid
xychart-beta
    title "xibe-ai/xibe 星数(近 8 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 564 --> 583
    line [565, 567, 569, 570, 576, 579, 580, 582]
```

2026-12-16 565 → 2026-12-24 582（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `46cfc4865061` · [字段定义](../../DATASET.md)*
