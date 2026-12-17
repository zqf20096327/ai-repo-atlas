# xibe-ai/xibe

⭐ 569 · C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/xibe-ai/xibe) · [官网](https://xibe.ai) · 组织维护

**终端里的 AI 结对编程工具：单二进制、多模型接入的 agent harness**

用 C++26 编写的终端 agent harness，以单个静态二进制发布，启动约 47 ms、空闲内存约 21 MB，无 Node/Python/Electron 依赖。模型决定做什么，harness 提供工具调用、OS 级沙箱（seccomp/Landlock/seatbelt/AppContainer）、本地检索引擎、模型路由与 TUI 界面；可通过订阅登录、API key、OpenAI 兼容端点或本地 Ollama 接入任意模型，线程内热切换。支持 MCP server、ACP 集成 Zed/JetBrains、脚本与 CI 调用、SSH 中继的离线主机模式。MIT 许可，面向在终端工作的开发者。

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

- 单静态二进制（约 23 MB），无 Node/Python/Electron 运行时依赖
- OS 强制沙箱：凭据文件掩码、文件工具限制在工作区内、网络代理拒绝 LAN 与云元数据
- 多种接入方式：Claude/ChatGPT/Copilot/Kimi 订阅登录、十余家 API key、OpenAI 兼容端点、本地 Ollama
- 全本地检索引擎与 Smart Mode 模型路由（旗舰模型规划、廉价模型执行）

## 适用场景

- 在终端中让 agent 修复失败测试、修改代码并运行验证
- 通过订阅或 API key 接入已有模型计划进行编码协作
- 在内网隔离机器上经 SSH 中继运行编码会话
- 在 CI 脚本中调用带工具的单次提示执行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L34: The model decides what to do; the **harness** is everything around it: the tools it can call, the
> L42:  a local model through Ollama. Switch mid-thread with `^P` and `^/`.
> L47: - **Everywhere you work.** In the terminal, inside Zed or JetBrains over ACP, as an MCP server, in

## 星数曲线

```mermaid
xychart-beta
    title "xibe-ai/xibe 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 564 --> 568
    line [565, 567]
```

2026-12-16 565 → 2026-12-17 567（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `a68d8f93777b` · [字段定义](../../DATASET.md)*
