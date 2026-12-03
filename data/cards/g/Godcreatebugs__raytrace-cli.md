# Godcreatebugs/raytrace-cli

⭐ 135 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Godcreatebugs/raytrace-cli) · [官网](https://www.raytracer.si/) · 组织维护 · 中文 README

**为编码 Agent 提供本地沙箱隔离与全程行为取证**

RayTrace 将 Claude Code 或 Codex 运行在隔离沙箱中：每个沙箱是 Lima Linux VM 内 gVisor 下的 Docker 容器，与宿主机文件和私有网络隔离。沙箱外的收集器记录每条命令的真实退出码、文件读写与网络连接，仪表盘分两层对照——Agent 报告的 Tool calls 与机器实际记录的 Sandbox evidence，支持按步骤重放 fork、下载变更 patch、生成 PR 报告。本地沙箱免费且 MIT 许可，不上传数据；云沙箱为可选团队服务。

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

- gVisor + Docker + Lima VM 三层隔离，Agent 无法关闭或篡改外部收集器
- Tool calls 与 Sandbox evidence 双层对照，暴露报告与实际行为的差异
- Playground 从任意步骤分叉重放，可换模型/消息/文件并用 npm test 等检查评分
- 文件风险评级与 restrict 机制，阻止 Agent 修改受限文件

## 适用场景

- 让编码 Agent 在隔离副本中工作，不触碰本机密钥与私有网络
- 核验 Agent 声称的测试通过与真实退出码是否一致
- 检测 Agent 是否访问任务外文件或发起意外网络连接
- 对比不同模型/提示在同一步骤上的重放结果

## 场景标签

`编码 Agent` `LLM 可观测性` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L53: RayTrace runs Claude Code or Codex in that isolated copy, records what actually
> L56: Each local sandbox is a Docker container under gVisor,
> L144: - **Recording:** a collector outside the sandbox, which the agent can't turn

## 星数曲线

```mermaid
xychart-beta
    title "Godcreatebugs/raytrace-cli 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 13 --> 146
    line [25, 24, 25, 111, 113, 122, 123, 130, 135]
```

2026-11-20 25 → 2026-12-03 135（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `23604f011feb` · [字段定义](../../DATASET.md)*
