# hooosberg/AgentLimb

⭐ 99 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让任意 MCP agent 控制真实 Chrome 多后台标签的本地桥**

由 Chrome 扩展与本地 MCP 桥（127.0.0.1）组成的工具，使支持 MCP 的 AI agent 能控制用户已登录的真实 Chrome 浏览器：多 profile 路由、后台多标签并发操作、原生静默文件上传、网络请求与控制台捕获、JS 执行与无障碍树读取。MIT 许可，无云端中继与遥测，零 npm 运行时依赖。授权通过复制连接提示完成，30 分钟窗口内首个连接的 agent 被信任；单控制器串行执行，任务忙碌时拒绝切换。提供侧边栏聊天界面。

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

- 复用真实登录态，后台多标签操作不抢占前台焦点
- upload_file 无 OS 对话框静默上传文件
- browser_batch 单次调用提交最多 20 个动作
- 同时连接最多 6 个 MCP host，按客户端分别保存信任

## 适用场景

- 让 AI agent 在已登录的浏览器里批量发布内容或填表
- 需要复用真实 Cookie 与扩展的浏览器自动化
- 多个 AI 客户端共享同一浏览器但串行控制

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: **AgentLimb is a cross-platform, MIT open-source Chrome extension + 100% local MCP bridge (`127.0.0.1`) that lets a
> L101: |Local host|`host/` `bin/`|MCP stdio server + local HTTP/SSE bridge|

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 61 --> 101
    line [64, 67, 68, 69, 71, 75, 77, 78, 81, 80, 82, 83, 86, 90, 92, 94, 95, 96, 97, 98, 98]
```

2026-11-08 64 → 2026-12-08 98（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `89be91060b9b` · [字段定义](../../DATASET.md)*
