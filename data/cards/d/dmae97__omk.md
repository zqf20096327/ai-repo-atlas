# dmae97/omk

⭐ 155 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/dmae97/omk) · 个人维护

**给开发者的终端 AI 编码代理：以自定检查通过才算完成目标**

以 TypeScript 编写、MIT 许可的终端 CLI 编码代理，核心机制是 /goal verify：用户先指定检查命令（如 npm test），代理每轮结束后重新运行该命令，仅当退出码为 0 时目标才标记完成。支持同一会话内用 /model 切换模型、/resume 恢复会话、按需加载 subagents/MCP/技能/扩展；内置 bash 默认在 sandbox-exec 或 bwrap 沙箱中无网络运行。需 Node.js 22.19+，也提供免 Node 的独立二进制。首次运行需订阅登录、API key 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /goal verify 验证门：目标仅在用户指定检查通过后完成
- 同一会话内 /model 切换模型，/resume 或 omk -c 恢复
- 内置 bash 默认沙箱化（sandbox-exec/bwrap），无网络、失败即关闭
- subagents、MCP、技能与扩展均为可选配置，默认单代理循环

## 适用场景

- 让代理修复失败测试，且必须通过回归检查才算完成
- 在同一会话中对比不同模型对同一代码任务的回答
- 在沙箱环境中让代理读取、编辑代码并运行命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L116: OMK is a lightweight, MIT-licensed AI coding agent for your terminal, written in
> L119: can serve as an open-source alternative to a single-provider agent such as
> L157: An AI saying “done” is not an acceptance check. With `/goal verify`, you choose

## 星数曲线

```mermaid
xychart-beta
    title "dmae97/omk 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-30", "2026-12-02", "2026-12-04"]
    y-axis "stars" 147 --> 156
    line [152, 148, 151, 152, 153, 154, 155, 155]
```

2026-11-01 152 → 2026-12-04 155（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `cfa5f515c4dc` · [字段定义](../../DATASET.md)*
