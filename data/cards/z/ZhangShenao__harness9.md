# ZhangShenao/harness9

⭐ 160 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ZhangShenao/harness9) · [官网](https://zhangshenao.github.io/harness9/) · 个人维护 · 中文 README

**给 Go 开发者的工具调用 Agent 运行时与 SDK**

用 Go 编写的工具调用 agent 运行时，提供三种入口：以 go get 嵌入的 SDK（Run/RunStream、context 取消、轮次与超时限制）、带 HTTP/SSE 与内存回放的 server、以及提供持久会话、工具审批与 Plan/Diff 审阅的 macOS 桌面应用。SDK 与 server 共享 agentengine，注册文件、shell 与 web 工具；桌面工作区默认以 Docker 作为 bash 沙箱后端，关闭沙箱则本地执行。提供 Linux/macOS 二进制与 SHA256 校验文件，README 给出 SWE-bench Lite 88.67% 的榜单结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SDK、HTTP/SSE server 与桌面应用三种运行入口共享同一 agentengine
- RunStream 流式输出、Go context 取消、轮次/工具超时/并行调用限制
- 桌面工作区默认 Docker 沙箱 bash 后端，支持工具审批与变更审阅
- 发布带 SHA256SUMS 校验的 Linux/macOS 二进制

## 适用场景

- 在 Go 服务中嵌入带工具调用的 agent
- 通过浏览器控制台或桌面应用运行并审阅 agent 会话
- 需要沙箱化 shell 执行的开发工作流

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: **A tool-calling agent runtime for Go**
> L13: Give an agent a model, a prompt and the tools it may call. Get the answer with `Run` or follow text, tool calls and
> L80: The SDK and server share agentengine. The server registers file, shell and web tools at startup. The SDK enables th

## 星数曲线

```mermaid
xychart-beta
    title "ZhangShenao/harness9 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 155 --> 161
    line [156, 158, 159, 158, 160, 160]
```

2026-12-18 156 → 2027-01-02 160（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7e116c14ea7f` · [字段定义](../../DATASET.md)*
