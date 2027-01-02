# xibe-ai/xibe

⭐ 588 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xibe-ai/xibe) · [官网](https://xibe.ai) · 组织维护

**终端里的 AI 结对编程代理：单静态二进制接入任意模型**

用 C++ 编写的终端 agent harness，以单个静态二进制分发，启动约 47 ms、空闲内存约 21 MB，无需 Node/Python/Electron。模型决定做什么，xibe 提供周边设施：工具集、OS 级沙箱（seccomp/Landlock/AppContainer）、本地检索引擎组织上下文、多模型路由。可用已订阅的 Claude/ChatGPT/Copilot/Kimi 账号登录，或配 API key、OpenAI 兼容端点与本地 Ollama。支持 Zed/JetBrains（ACP）、MCP 双向、CI 脚本与 SSH 隔离机模式；源码构建需 C++26 工具链。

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

- 单一静态二进制（Linux x86_64/aarch64、macOS、Windows），毫秒级启动
- 沙箱默认开启：凭据文件掩码、网络代理限制 LAN/localhost/云元数据
- 多提供商接入：订阅登录或十余家 API key，线程内 ^P/^/ 热切换
- 完全本地检索引擎（search_code/search_docs），可选 ollama 嵌入模型

## 适用场景

- 在终端里让 AI 代理修复失败测试、读代码并打补丁
- 用已订阅的 Claude/ChatGPT/Copilot 套餐驱动编码代理
- 在无外网服务器上通过 SSH 中继运行隔离会话
- 在 CI 脚本中以 --json/--read-only 运行单次提示

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An agent harness for your terminal.** Ready to type in 47 ms, 21 MB of memory while idle.
> L35: The model decides what to do; the **harness** is everything around it: the tools it can call, the
> L41: - **Any model.** Sign in with the Claude Pro/Max, ChatGPT, GitHub Copilot or Kimi plan you already

## 星数曲线

```mermaid
xychart-beta
    title "xibe-ai/xibe 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 563 --> 589
    line [565, 567, 569, 570, 576, 579, 580, 582, 581, 583, 584, 586, 587, 587]
```

2026-12-16 565 → 2027-01-02 587（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `8e731bbec64f` · [字段定义](../../DATASET.md)*
