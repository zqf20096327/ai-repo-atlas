# greekr4/rever-browser

⭐ 91 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/greekr4/rever-browser) · [官网](https://github.com/greekr4/rever-browser/releases/latest) · 个人维护 · 中文 README

**面向 Web 逆向工程的 AI agent 桌面浏览器，映射站点 API**

用 Rust 和 Servo 引擎构建的 macOS 桌面浏览器，记录标签页发出的每个请求并生成 API Map。提供两种扫描：API Scan 驱动站点并映射可达 API（对非自有站点只记录不发送改数据请求），Red Team 检查安全漏洞并出具报告。内置 agent 聊天运行 Claude Code 及任何 ACP 协议 agent，外部编码 agent 通过随应用附带的 revb CLI 驱动浏览器。扫描报告可导出 CLI 命令与 OpenAPI 3.1。发布版仅限 macOS Apple Silicon，Windows 需源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- API Scan 映射站点全部 API，含点击/输入才触发的调用
- 内置聊天运行 Claude Code 及 ACP 协议 agent，外部 agent 经 revb CLI 驱动
- 扫描结果导出为 CLI 命令与 OpenAPI 3.1 格式
- 安全围栏：非自有站点的写请求只记录不发送

## 适用场景

- 分析第三方网页背后的 API 调用以便做集成
- 对自己拥有/授权的站点做 API 安全测试
- 让编码 agent 代替自己浏览站点并逆向其接口

## 场景标签

`浏览器自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L25: Rever's own agent chat runs Claude Code, and Codex or any other agent that speaks ACP (Agent Client Protocol). Codi
> L40: If Rever is not running, `revb` starts it. Run `revb upgrade` yourself when a new release is out. The scans run Cla
> L136: Releases are macOS only (Apple Silicon). On Windows, build it from source.

## 星数曲线

```mermaid
xychart-beta
    title "greekr4/rever-browser 星数(近 19 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-29"]
    y-axis "stars" 60 --> 93
    line [62, 63, 65, 73, 74, 75, 76, 77, 78, 79, 81, 82, 84, 85, 86, 87, 88, 91, 91]
```

2026-11-30 62 → 2026-12-29 91（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0e96d1617e26` · [字段定义](../../DATASET.md)*
