# RayTrace-Inc/RayTrace

⭐ 149 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/RayTrace-Inc/RayTrace) · [官网](https://www.raytracer.si/) · 组织维护

**为编码 agent 提供本地沙箱隔离与行为取证的面板工具**

RayTrace 将 Claude Code 或 Codex 运行在由 Docker 容器（gVisor）、Lima Linux VM 构成的隔离沙箱中，项目副本进入沙箱，外部采集器记录每条命令的真实退出码、文件读写与网络连接，agent 无法关闭或篡改。仪表盘分两层展示：agent 报告的 Tool calls 与机器看到的 Sandbox evidence，并可导出文件差异为补丁、从任意步骤 fork 重放会话。本地沙箱免费且 MIT 许可，云端沙箱为可选；命令严重度评级与链式归因概率需自行配置模型密钥。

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

- 沙箱外采集器记录命令、真实退出码、文件改动与网络连接
- Tool calls 与 Sandbox evidence 双层对照展示 agent 报告与实际行为
- 任意步骤 fork 重放（Playground），可加 npm test 等检查对比结果
- Initial scan 对文件按改动风险评分并支持限制 agent 修改

## 适用场景

- 在隔离环境中运行编码 agent 并核对其报告与实际执行的差异
- 检查 agent 是否访问了任务外文件或发起外部网络连接
- 将沙箱内完成的工作以补丁形式取回本地仓库
- 重放会话对比不同模型或修改后的结果

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L53: RayTrace runs Claude Code or Codex in that isolated copy, records what actually
> L56: Each local sandbox is a Docker container under gVisor,
> L63: The dashboard has two layers. **Tool calls** are what the agent reported.

## 星数曲线

```mermaid
xychart-beta
    title "RayTrace-Inc/RayTrace 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 144 --> 150
    line [145, 149, 149]
```

2026-12-04 145 → 2026-12-06 149（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c5a1ceaa4ac4` · [字段定义](../../DATASET.md)*
