# dmae97/omk

⭐ 155 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/dmae97/omk) · 个人维护

**终端里的开源 AI 编码 agent：以自定义检查判定目标完成**

TypeScript 编写的终端 CLI 编码 agent，核心机制是 /goal verify 验收门：用户指定检查命令，OMK 在每个 settled turn 后重复运行，仅当退出码为 0 才判定目标完成。支持同一会话内用 /model 切换模型、/resume 恢复会话、可选的 subagents/MCP/skills 扩展。内置 bash 默认在 sandbox-exec 或 bwrap 沙箱中无网络运行。提供独立二进制（免 Node.js，macOS/Linux）与 npm 安装两种途径，Windows 构建随 release 附带；验证运行（omk run）仅在 Linux + bwrap 下可用。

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

- /goal verify 验收门：目标仅在自定义检查通过后完成
- 一个会话内通过 /model 切换模型，支持 /resume 恢复
- 默认沙箱化 bash（sandbox-exec/bwrap，无网络，fail closed）
- subagents、MCP、skills、扩展均为 opt-in 配置加载

## 适用场景

- 让 AI 修复失败测试，以项目自身测试命令作为验收门
- 在同一编码会话中按任务阶段切换不同模型
- 在沙箱中限制 agent 的 shell 命令权限与网络访问

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L124: OMK is a lightweight, MIT-licensed AI coding agent for your terminal, written in
> L126: mark a goal done only when your own check passes. It is a standalone CLI, so it
> L156: - **Done means a passing check.** `/goal verify <command>` completes a goal only when your check passes on the cur

## 星数曲线

```mermaid
xychart-beta
    title "dmae97/omk 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 147 --> 156
    line [152, 148, 151, 152, 153, 154, 155, 155]
```

2026-11-02 152 → 2026-12-05 155（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `654ee32d5463` · [字段定义](../../DATASET.md)*
