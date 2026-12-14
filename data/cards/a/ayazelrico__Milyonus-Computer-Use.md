# ayazelrico/Milyonus-Computer-Use

⭐ 3 · Swift · 推送 2026-11-01 · [GitHub](https://github.com/ayazelrico/Milyonus-Computer-Use) · [官网](https://www.milyonus.com) · 个人维护

**macOS 上 LLM 受控操作桌面的 Swift 基座与 MCP 服务器**

用 Swift 6.2 编写的原生框架，把 agent 宿主连接到一个可见的 macOS 配套应用：宿主提出操作，配套应用在执行前检查已批准会话、前台 fixture、新鲜观测与目标，结果带效果与验证信息。提供 MCP over stdio、类型化 Swift SDK、可选 XPC 通道等接入路径，内置会话租约（5 分钟过期、心跳续租）、幂等键、动作/时间预算与无进展停止等约束机制。当前为仅限 fixture 的开发预览，桌面操作被限制在随附测试应用内，无跨平台支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生审批 UI：模型无法通过 MCP 自行批准会话
- 类型化执行契约：观测、作用域目标、会话代际与幂等键
- 有界 agent 运行：推理后刷新观测、动作/时间预算、无进展停止
- MCP stdio 与 Swift SDK 双接入路径，协议版本协商失败即显式报错

## 适用场景

- 让 LLM agent 在人工审批下对 macOS 执行受控桌面操作
- 为 agent 宿主接入 MCP 计算机使用工具链
- 在 fixture 环境中做原生文本/点击操作的回归验证

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: A native Swift foundation for controlled computer use on macOS.
> L8: Visible operator controls · Typed contracts · MCP · Bounded agent orchestration
> L17: Milyonus Computer Use connects an agent host to a visible macOS companion. The host proposes an operation; the comp

## 星数曲线

```mermaid
xychart-beta
    title "ayazelrico/Milyonus-Computer-Use 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `eb3a269a2333` · [字段定义](../../DATASET.md)*
