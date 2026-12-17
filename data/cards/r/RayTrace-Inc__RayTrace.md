# RayTrace-Inc/RayTrace

⭐ 165 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/RayTrace-Inc/RayTrace) · [官网](https://www.raytracer.si/) · 组织维护 · 中文 README

**为编码 agent 提供本地沙箱隔离与全程行为审计记录**

将 Claude Code 或 Codex 运行在 Docker+gVisor+Lima 构建的 Linux VM 隔离沙箱中，由沙箱外的采集器记录每条命令的真实退出码、文件读写与网络连接，并与 agent 上报的 tool calls 双层对照展示于本地仪表盘（默认 127.0.0.1:8797）。支持文件风险评估与限制、逐步快照 fork 重放（Playground）、会话搜索与 PR 报告。本地沙箱免费且 MIT 许可，云端沙箱可选；链路归因与解释功能需用户自行配置模型。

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

- 沙箱外采集器记录命令、退出码、文件变更与网络连接，agent 无法关闭
- Tool calls 与 Sandbox evidence 双层对照，文件 diff 可导出为 patch
- Playground 从任意步骤 fork 重放并对比结果（可加 npm test 检查）
- 提供 npm/PyPI CLI 与 MCP 接入，本地数据不上传

## 适用场景

- 在本地隔离环境中运行 Claude Code/Codex 而不暴露本机文件
- 核对 agent 声称的测试结果与真实执行记录是否一致
- 比较不同模型或消息修改下 agent 行为的差异

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L53: RayTrace runs Claude Code or Codex in that isolated copy, records what actually
> L56: Each local sandbox is a Docker container under gVisor,
> L63: The dashboard has two layers. **Tool calls** are what the agent reported.

## 星数曲线

```mermaid
xychart-beta
    title "RayTrace-Inc/RayTrace 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 143 --> 168
    line [145, 149, 148, 151, 157, 160, 161, 163, 165, 166, 165]
```

2026-12-04 145 → 2026-12-17 165（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `37bc45aac172` · [字段定义](../../DATASET.md)*
